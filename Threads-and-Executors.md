Current Threads/Executors
=========================

**AbstractXMPPConnection**
- executorService (ThreadPoolExecutor, minSize=1(?), maxSize=1) used to invoke collectors and eventually a singleThreadedExecutor for listeners, has a queue size of 100
- removeCallbacksService (ScheduledExecutorService, minSize=1(?), maxSize=1) used to remove pending callbacks after a timeout
- cachedExecutorService (CachedThreadPool, minSize=0, maxSize=inf) used for Smack's asyncGo() API, which includes async listeners
- singleThreadedExecutorService (SingleThreadExecutor, minSize=0, maxSize=1) used to invoke listeners, TODO queue size?

**XMPPTCPConnection**
- reader thread
- writer thread

**PingManager**
- executorService (SingleThreadedScheduledExecutor, minSize=?, maxSize=1) used to schedule server pings


Thoughts
========

- XMPPTCPConnection could use NIO and therefore use a single thread
- sharing cachedExecutorService accross connections yields no benefit, as it's min core pool size is 0
- remove callbacks service could eventually be shared
- executorService's main (/only?) purpose is being a buffer, i.e. its queue. The other reason it exists is that it's core pool size is one, i.e. there is always one thread ready for work



MultipleQueueNonConcurrentExecutionThreadSharingExecutor

DRAFT/WIP: May summons dragons when implemented and executed.

```
AtomicInteger queuesState;

put(Runnable runnable, int queueID) {
  queues[queueID].put(runnable);
  queuesState++;
  if (!inExecution[queueId] && currentWorkers < maxWorkers) {
    // create new worker
  }
}

workerLoop() {
  Runnable work = null;
  int savedQueueState = queuesState;
  for (int i = 0; i < maxQueues; i++)
    synchronized (queues[i]) {
      if (queues[i].isEmpty()) continue;
      if (inExecution[i]) continue;
      work = queues[i].pop();
      inExecution[i] = true;
    }
    work();
    inExecution[i] = false;
  }
  synchronized (this) {
    if (savedQueuedState == queuesState) // if no new work
      if (currentWorkers > minWorkers) {
       currentWorkers--;
       return;
      } else {
         // sleep until new work
      }
    }
  }
}
```