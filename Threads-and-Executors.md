Current Threads/Executors
=========================

- executorService (ThreadPoolExecutor, maxSize=1) used to invoke collectors and eventually a singleThreadedExecutor for listeners
- removeCallbacksService (ScheduledExecutorService, maxSize=1) used to remove pending callbacks after a timeout
- cachedExecutorService (CachedThreadPool) used for Smack's asyncGo() API, which includes async listeners
- singleThreadedExecutorService (SingleThreadExecutor, maxSize=1) used to invoke listeners

- reader thread
- writer thread

- PingManager schedulePing

