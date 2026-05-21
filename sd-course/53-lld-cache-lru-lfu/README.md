# 53 — LLD: LRU and LFU Cache

## 1. LRU Cache

### Requirements
- `get(key)`, `put(key, value)` in O(1).
- When full, evict least-recently-used.

### Approach

`HashMap<K, Node>` + doubly linked list.
- HashMap: O(1) lookup of node.
- Doubly linked list: maintain order; head = most recent; tail = least.
- On `get`: move node to head.
- On `put`: insert at head; if over capacity, remove from tail.

### Implementation

```java
class LRUCache<K, V> {
    static class Node<K, V> {
        K key; V value;
        Node<K, V> prev, next;
        Node(K k, V v) { key = k; value = v; }
    }

    int capacity;
    Map<K, Node<K, V>> map = new HashMap<>();
    Node<K, V> head = new Node<>(null, null);     // dummy
    Node<K, V> tail = new Node<>(null, null);

    LRUCache(int cap) {
        capacity = cap;
        head.next = tail;
        tail.prev = head;
    }

    public V get(K key) {
        Node<K, V> n = map.get(key);
        if (n == null) return null;
        moveToHead(n);
        return n.value;
    }

    public void put(K key, V value) {
        Node<K, V> n = map.get(key);
        if (n != null) {
            n.value = value;
            moveToHead(n);
            return;
        }
        n = new Node<>(key, value);
        map.put(key, n);
        addToHead(n);
        if (map.size() > capacity) {
            Node<K, V> lru = tail.prev;
            removeNode(lru);
            map.remove(lru.key);
        }
    }

    private void addToHead(Node<K, V> n) {
        n.next = head.next;
        n.prev = head;
        head.next.prev = n;
        head.next = n;
    }
    private void removeNode(Node<K, V> n) {
        n.prev.next = n.next;
        n.next.prev = n.prev;
    }
    private void moveToHead(Node<K, V> n) {
        removeNode(n);
        addToHead(n);
    }
}
```

LeetCode 146.

### Java's `LinkedHashMap` shortcut

```java
class LRU<K, V> extends LinkedHashMap<K, V> {
    int cap;
    LRU(int cap) { super(cap, 0.75f, true); this.cap = cap; }
    @Override protected boolean removeEldestEntry(Map.Entry<K, V> e) { return size() > cap; }
}
```

---

## 2. LFU Cache

### Requirements
- O(1) get/put.
- When full, evict least-frequently-used. Tie: least-recently-used.

### Approach

Three maps:
- `keyToNode`: K → Node (with key, value, freq).
- `freqToList`: freq → doubly linked list of nodes at that freq.
- `minFreq`: current minimum frequency.

On `get`:
- Look up node; increment freq; move to new freq's list.
- Update minFreq if needed.

On `put`:
- If exists: update value + freq.
- Else: if at capacity, evict from minFreq's list (head/tail per LRU within that freq).

### Implementation

```java
class LFUCache<K, V> {
    static class Node<K, V> {
        K key; V value; int freq;
        Node<K, V> prev, next;
        Node(K k, V v) { key = k; value = v; freq = 1; }
    }

    int capacity, size, minFreq;
    Map<K, Node<K, V>> keyToNode = new HashMap<>();
    Map<Integer, DLL<K, V>> freqToList = new HashMap<>();    // doubly linked list

    LFUCache(int cap) { capacity = cap; }

    public V get(K key) {
        Node<K, V> n = keyToNode.get(key);
        if (n == null) return null;
        increase(n);
        return n.value;
    }

    public void put(K key, V value) {
        if (capacity == 0) return;
        Node<K, V> n = keyToNode.get(key);
        if (n != null) { n.value = value; increase(n); return; }
        if (size == capacity) {
            DLL<K, V> minList = freqToList.get(minFreq);
            Node<K, V> evict = minList.removeTail();
            keyToNode.remove(evict.key);
            size--;
        }
        Node<K, V> nn = new Node<>(key, value);
        keyToNode.put(key, nn);
        freqToList.computeIfAbsent(1, k -> new DLL<>()).addToHead(nn);
        size++;
        minFreq = 1;
    }

    private void increase(Node<K, V> n) {
        DLL<K, V> oldList = freqToList.get(n.freq);
        oldList.remove(n);
        if (oldList.isEmpty() && minFreq == n.freq) minFreq++;
        n.freq++;
        freqToList.computeIfAbsent(n.freq, k -> new DLL<>()).addToHead(n);
    }
    // DLL = simple doubly linked list with addToHead, remove, removeTail
}
```

LeetCode 460. Trickier; main pitfall is updating `minFreq`.

---

## 3. Aspects to know

- HashMap + DLL → O(1) for both get and put.
- LFU adds frequency dimension (per-freq DLL).
- LinkedHashMap shortcut for LRU.
- Real-world: Caffeine (Java) implements W-TinyLFU — modern hybrid; near-optimal hit rate.

---

**Next:** [54-lld-rate-limiter](../54-lld-rate-limiter/)
