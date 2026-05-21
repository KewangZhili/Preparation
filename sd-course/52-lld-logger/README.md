# 52 — LLD: Multi-Level Logger

## 1. Requirements

- Levels: TRACE, DEBUG, INFO, WARN, ERROR, FATAL.
- Per-class / per-package log levels.
- Multiple sinks (console, file, network).
- Async writes for performance.
- Format customization.

---

## 2. Class skeleton

```java
enum LogLevel {
    TRACE(0), DEBUG(1), INFO(2), WARN(3), ERROR(4), FATAL(5);
    final int rank;
    LogLevel(int r) { this.rank = r; }
    boolean shouldLog(LogLevel target) { return this.rank >= target.rank; }
}

interface LogSink {
    void write(LogEvent e);
    void flush();
}

class ConsoleSink implements LogSink {
    Formatter fmt;
    public void write(LogEvent e) { System.out.println(fmt.format(e)); }
    public void flush() {}
}

class FileSink implements LogSink {
    BufferedWriter writer;
    Formatter fmt;
    public void write(LogEvent e) {
        try { writer.write(fmt.format(e)); writer.newLine(); }
        catch (IOException ex) { /* ... */ }
    }
    public void flush() { try { writer.flush(); } catch (IOException ex) {} }
}

class LogEvent {
    Instant ts;
    LogLevel level;
    String logger;
    String message;
    Throwable cause;
}

interface Formatter {
    String format(LogEvent e);
}

class JsonFormatter implements Formatter { /* ... */ }
class TextFormatter implements Formatter { /* ... */ }

class Logger {
    String name;
    LogLevel threshold;
    List<LogSink> sinks;

    void log(LogLevel level, String msg) { log(level, msg, null); }
    void log(LogLevel level, String msg, Throwable cause) {
        if (!threshold.shouldLog(level)) return;
        LogEvent e = new LogEvent(Instant.now(), level, name, msg, cause);
        for (LogSink s : sinks) s.write(e);
    }
    void info(String s)  { log(LogLevel.INFO, s); }
    void error(String s, Throwable t) { log(LogLevel.ERROR, s, t); }
    // ...
}

class LoggerFactory {
    static Map<String, Logger> loggers = new HashMap<>();
    static LogConfig config;

    static synchronized Logger getLogger(String name) {
        return loggers.computeIfAbsent(name, n -> new Logger(n, config.thresholdFor(n), config.sinksFor(n)));
    }
}
```

---

## 3. Async logging

For high-volume:

```java
class AsyncSink implements LogSink {
    BlockingQueue<LogEvent> queue = new LinkedBlockingQueue<>();
    LogSink delegate;
    Thread worker;

    AsyncSink(LogSink delegate) {
        this.delegate = delegate;
        worker = new Thread(() -> {
            while (true) {
                LogEvent e = queue.take();
                delegate.write(e);
            }
        });
        worker.setDaemon(true);
        worker.start();
    }
    public void write(LogEvent e) { queue.offer(e); }
    public void flush() { delegate.flush(); }
}
```

Risk: queue overflow on burst. Bounded queue with drop-old policy or backpressure.

---

## 4. Patterns used

- **Strategy** — Formatter, Sink.
- **Decorator** — AsyncSink wraps any other Sink.
- **Singleton** (LoggerFactory).
- **Observer** — alternative pattern: events publish to multiple sinks.

---

## 5. Configuration

Hierarchical: `com.example.foo` inherits from `com.example` inherits from root.

```properties
logger.root.level = INFO
logger.com.example.level = DEBUG
logger.com.example.api.level = TRACE
```

`getLogger("com.example.api.MyClass")` walks up the hierarchy to find applicable level.

---

## 6. Real-world

This is essentially what SLF4J + Logback / Log4j2 implement. In an interview, sketch the structure and discuss async + level hierarchy.

---

**Next:** [53-lld-cache-lru-lfu](../53-lld-cache-lru-lfu/)
