## Pseudocode: stellar-core/src/util/Scheduler.cpp

Fair-share action scheduler that assigns named action queues
to a priority queue ordered by total service time, ensuring
no single queue starves others. Supports droppable actions
and overload detection.

### ActionQueue::isInIdleList

```
→ mIdlePosition != idle_list.end()
```

### ActionQueue::addToIdleList

```
ASSERT: not in idle list
ASSERT: queue is empty
prepend self to idle_list
mIdlePosition = idle_list.begin()
```

### ActionQueue::removeFromIdleList

```
ASSERT: in idle list
ASSERT: queue is empty
erase mIdlePosition from idle_list
mIdlePosition = idle_list.end()
```

### ActionQueue::isOverloaded

```
GUARD actions is empty         → false
time_in_queue = now - front.enqueue_time
→ time_in_queue > latency_window
```

### ActionQueue::tryTrim

```
n = 0
while type == DROPPABLE_ACTION
      and actions not empty
      and isOverloaded(latency_window, now):
  pop front action
  n += 1
→ n
```

### ActionQueue::enqueue

```
element = Element(clock, action)
append element to actions
```

### ActionQueue::runNext

```
before = clock.now()
action = pop front action from queue

"on cleanup:"
  after = clock.now()
  duration = after - before
  MUTATE total_service =
    max(total_service + duration, min_total_service)
  last_service = after

execute action()
```

### Scheduler (constructor)

```
mRunnableActionQueues = priority queue ordered by
  total_service descending (least-served first)
mClock = clock
mLatencyWindow = latency_window
setOverloaded(false)
```

### trimSingleActionQueue

```
trimmed = queue.tryTrim(latency_window, now)
MUTATE stats.actions_dropped += trimmed
MUTATE mSize -= trimmed
```

### trimIdleActionQueues

```
GUARD idle_queues is empty     → return
old = idle_queues.back()
if old.last_service + latency_window < now:
  ASSERT: old is empty
  remove old from all_queues map
  old.removeFromIdleList()
```

### shutdown

```
GUARD already shutdown         → return
mIsShutdown = true
clear all_queues
reset runnable_queues priority queue
clear idle_queues
mSize = 0
```

### setOverloaded

```
if overloaded:
  mOverloadedStart = clock.now()
else:
  mOverloadedStart = time_point::max
```

### enqueue

```
GUARD mIsShutdown              → return

key = (name, type)
if key not in all_queues:
  MUTATE stats.queues_from_fresh += 1
  queue = new ActionQueue(name, type, idle_list)
  insert queue into all_queues
  push queue onto runnable_queues
else:
  if queue is in idle list:
    ASSERT: queue is empty
    MUTATE stats.queues_from_idle += 1
    queue.removeFromIdleList()
    push queue onto runnable_queues

MUTATE stats.actions_enqueued += 1
queue.enqueue(clock, action)
MUTATE mSize += 1
```

**Calls**: [`ActionQueue::enqueue`](#actionqueueenqueue), [`ActionQueue::removeFromIdleList`](#actionqueueremovefromidlelist)

### runOne

```
start = clock.now()
trimIdleActionQueues(start)

GUARD runnable_queues is empty → return 0
ASSERT: mSize == 0 when empty

queue = pop top from runnable_queues
trimSingleActionQueue(queue, start)

"on cleanup: return queue to idle or active"
  now = clock.now()
  if queue.isOverloaded(latency_window, now):
    if not currently overloaded:
      setOverloaded(true)
  else if currently overloaded:
    overloaded = any queue in all_queues
      is overloaded
    if not overloaded:
      setOverloaded(false)

  if queue is empty:
    MUTATE stats.queues_suspended += 1
    queue.addToIdleList()
  else:
    push queue back onto runnable_queues

if queue not empty:
  "pass minimum service floor so new queues
   don't get unfairly prioritized"
  min_total_service =
    max_total_service - latency_window
  MUTATE mSize -= 1
  MUTATE stats.actions_dequeued += 1
  "on cleanup: update max_total_service"
    max_total_service =
      max(queue.total_service, max_total_service)
    current_action_type = NORMAL_ACTION
  current_action_type = queue.type
  queue.runNext(clock, min_total_service)

→ 1
```

**Calls**: [`trimIdleActionQueues`](#trimidleactionqueues), [`trimSingleActionQueue`](#trimsingleactionqueue), [`ActionQueue::runNext`](#actionqueuerunnext), [`setOverloaded`](#setoverloaded)

### getOverloadedDuration

```
now = clock.now()
if now > overloaded_start:
  → (now - overloaded_start) rounded up to seconds
else:
  → 0 seconds
```

### currentActionType

```
→ mCurrentActionType
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~260   | ~150       |
| Functions     | 18     | 16         |
