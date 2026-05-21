# 34 — HLD: Uber / Ride-Hailing

## 1. Requirements

**Functional:**
- Rider requests ride; matched to nearest driver.
- Real-time driver location updates.
- Real-time price estimation, surge.
- Trip tracking, ETA, fare calculation.
- Payments.

**Non-functional:**
- 1M+ trips/day in major markets; 10M+ globally.
- < 5s rider-to-driver match.
- High availability — must work in localized regions even if other regions fail.

---

## 2. Estimates

- 100M users; 5M concurrent (active drivers + riders) at peak.
- Driver location updates: every 4s → ~ 1M drivers × 0.25/s = 250k updates/sec.
- Rides per day: 30M.
- Storage of trips: ~ 1 KB/trip × 30M = 30 GB/day = 11 TB/year.

---

## 3. API

```
POST /rides    { pickup, dropoff }    → { rideId, driverInfo, eta }
WS    /location updates from driver
GET  /rides/:id status
POST /rides/:id complete
```

---

## 4. Architecture

```
Driver app  ←→  Driver gateway (WS) → Location service → GeoIndex (Redis Geo or Quadtree shards)
                                                                ↓
Rider app   →  Rider service → Matching service → finds nearest drivers via GeoIndex
                                  ↓
                              Trip service → Trip DB (sharded by region)
                                  ↓
                              Pricing service (surge)
                                  ↓
                              Payment service (Stripe-like)
                                  ↓
                              Notification service (push)
```

Plus Kafka for events: trip-created, driver-located, trip-completed.

---

## 5. Deep dive: matching

When rider requests:
1. Rider service receives request.
2. Matching service queries GeoIndex: drivers within 1 km, available, with pickup-feasible.
3. Pick closest by ETA (not just distance — traffic matters).
4. Send offer to driver(s); first to accept wins.
5. Confirmed match → notify rider.

The GeoIndex:
- **Geohash / Quadtree / Uber's H3**: hierarchical spatial index.
- **Redis Geo**: built-in `GEOADD`, `GEORADIUS`. Works to a few hundred thousand points.
- For Uber-scale, custom H3-based store sharded by region.

---

## 6. Deep dive: location updates

500k–1M drivers each sending location every 4s → 250k updates/sec global.

Don't write each one to a database. Use:
- Redis (write-through to GeoIndex).
- In-memory shards by region.
- Periodically persist to DB for analytics.

For trip in progress, location updates also stream to rider via WebSocket.

---

## 7. Sharding by region (geo-sharding)

Cities are independent: a trip in Tokyo doesn't touch San Francisco's data.

Shard everything by region/city:
- `region:tokyo` → its own DB partition + GeoIndex shard + matching service instance.

Failure isolation: SF outage doesn't affect Tokyo.

---

## 8. Pricing / surge

Real-time supply / demand:
- Region demand = open ride requests in last N minutes.
- Region supply = available drivers.
- Surge = f(demand / supply).

Computed every minute, region by region, by a streaming pipeline (Flink / Spark Streaming).

---

## 9. Trip tracking

Once matched, a trip lifecycle:
- `pending`: driver going to rider.
- `picked_up`: rider in car.
- `in_progress`: en route.
- `completed`: dropoff.
- `cancelled`.

Trip state stored in DB. State changes published as Kafka events for analytics, fraud detection, etc.

---

## 10. Payment

After completion, payment service charges via payment processor (Stripe). Idempotent (Module 18). Retries safe.

---

## 11. Bottlenecks

- **Hot region**: NYE in city center; matching latency goes up. Pre-scale workers.
- **GeoIndex hot shards**: heavy traffic in one cell. Sub-shard.
- **Push notifications during surge**: vendor rate limits.

---

## 12. Failure modes

- **Matching service slow** → rider sees "no drivers"; can manually retry.
- **Region partition** → degrade to read-only (show drivers but can't book).
- **Payment provider down** → queue retries.

---

## 13. Trade-offs

- Eventual consistency on location updates is fine.
- Trip state changes: strong consistency (don't double-charge).
- Driver can't be assigned to two rides simultaneously: distributed lock during matching (Redis SETNX).

---

**Next:** [35-hld-youtube-netflix](../35-hld-youtube-netflix/)
