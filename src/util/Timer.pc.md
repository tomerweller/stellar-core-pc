## Pseudocode: stellar-core/src/util/Timer.cpp

Virtual clock implementation supporting both real-time and
virtual-time modes. Provides timer events, a fair-share
action scheduler, and time conversion utilities.

CONST CRANK_TIME_SLICE = 500ms
CONST CRANK_EVENT_SLICE = 100
CONST SCHEDULER_LATENCY_WINDOW = 5s

### VirtualClock (constructor)

```
mode = given mode
scheduler = new Scheduler(self, SCHEDULER_LATENCY_WINDOW)
real_timer = new timer on io_context
```

### VirtualClock::now

```
if mode == REAL_TIME:
  → steady_clock::now()
else:
  lock virtual_now_mutex
  → mVirtualNow
```

### VirtualClock::system_now

```
if mode == REAL_TIME:
  → system_clock::now()
else:
  lock virtual_now_mutex
  offset = mVirtualNow.time_since_epoch()
  → system_clock::time_point(offset)
```

### VirtualClock::maybeSetRealtimer

```
GUARD mode != REAL_TIME         → return
next_time = next()
GUARD next_time == timer.expires_at → return
timer.expires_at(next_time)
timer.async_wait:
  if error == operation_aborted:
    increment cancel_events counter
  else:
    advanceToNow()
```

**Calls**: [`next`](#virtualclocknext), [`advanceToNow`](#virtualclockadvancetonow)

### VirtualClock::next

```
ASSERT: thread is main
least = time_point::max
if events not empty:
  if events.top().when < least:
    least = events.top().when
→ least
```

### VirtualClock::from_time_t

```
→ epoch + seconds(timet)
```

### VirtualClock::to_time_t

```
→ point.time_since_epoch() as seconds
```

### VirtualClock::systemPointToTm

```
rawtime = to_time_t(point)
→ gmtime(rawtime)
```

**Calls**: [`to_time_t`](#virtualclockto_time_t)

### VirtualClock::tmToSystemPoint

```
tt = timegm(t)
→ system_time_point() + seconds(tt)
```

### VirtualClock::isoStringToTm

```
parse iso string with format
  "%Y-%m-%dT%H:%M:%SZ"
GUARD parse failed → error "Could not parse"
→ parsed tm
```

### VirtualClock::tmToISOString

```
format tm as "%Y-%m-%dT%H:%M:%SZ"
ASSERT: formatted length matches expected
→ formatted string
```

### VirtualClock::systemPointToISOString

```
→ tmToISOString(systemPointToTm(point))
```

**Calls**: [`tmToISOString`](#virtualclocktmtoisostring), [`systemPointToTm`](#virtualclocksystempointtotm)

### VirtualClock::enqueue

```
GUARD destructing              → return
ASSERT: thread is main
push event onto priority queue
maybeSetRealtimer()
```

**Calls**: [`maybeSetRealtimer`](#virtualclockmaybesetrealtimer)

### VirtualClock::flushCancelledEvents

"Flushing all canceled events immediately can lead
to O(n^2) if many events are canceled one at a time.
By ignoring O(n) flushes, we batch iterations and
restore O(n) performance."

```
GUARD destructing              → return
if flushes_ignored <= events.size():
  flushes_ignored += 1
  → return
ASSERT: thread is main

to_keep = []
while events not empty:
  e = events.top()
  if not e.triggered:
    append e to to_keep
  pop from events

flushes_ignored = 0
events = new priority queue from to_keep
maybeSetRealtimer()
```

**Calls**: [`maybeSetRealtimer`](#virtualclockmaybesetrealtimer)

### VirtualClock::cancelAllEvents

```
ASSERT: thread is main
was_empty = events.empty()
while events not empty:
  ev = events.top()
  pop from events
  ev.cancel()
events = new empty priority queue
→ not was_empty
```

### VirtualClock::shutdown

```
GUARD already stopped          → return
"drain all events"
while cancelAllEvents() returns true:
  continue
io_context.stop()
lock pending_action_queue_mutex
  clear pending_action_queue
scheduler.shutdown()
```

**Calls**: [`cancelAllEvents`](#virtualclockcancelallevents), REF: Scheduler::shutdown

### VirtualClock::setCurrentVirtualTime (time_point)

```
ASSERT: mode == VIRTUAL_TIME
lock virtual_now_mutex
"maintain monotonicity in VIRTUAL_TIME mode"
ASSERT: t >= mVirtualNow
mVirtualNow = t
```

### VirtualClock::setCurrentVirtualTime (system_time_point)

```
offset = t.time_since_epoch()
setCurrentVirtualTime(time_point(offset))
```

### VirtualClock::sleep_for

```
if mode == VIRTUAL_TIME:
  setCurrentVirtualTime(now() + us)
else:
  thread_sleep(us)
```

### VirtualClock::shouldYield

```
if mode == VIRTUAL_TIME:
  → true
else:
  duration = now() - last_dispatch_start
  → duration > CRANK_TIME_SLICE
```

### VirtualClock::isStopped

```
→ io_context.stopped()
```

### Helper: crankStep

```
event_count = 0
time_limit = clock.now() + CRANK_TIME_SLICE / divisor
total_progress = 0
while clock.now() < time_limit
      and event_count < CRANK_EVENT_SLICE / divisor:
  event_count += 1
  step_progress = step()
  total_progress += step_progress
  if step_progress == 0:
    break
→ total_progress
```

### VirtualClock::crank

```
GUARD destructing              → 0
progress = 0
last_dispatch_start = now()
cancel_events = 0

if mode == REAL_TIME:
  progress += advanceToNow()

"dispatch IO events with overload bias"
last_dispatch_start = now()
overloaded_secs = min(30,
  scheduler.getOverloadedDuration())
io_divisor = 2^overloaded_secs
progress += crankStep(io_context.poll_one,
  io_divisor)

"dispatch scheduled actions"
last_dispatch_start = now()
progress += crankStep(scheduler.runOne)

"subtract timer cancellations"
progress -= cancel_events

if mode == VIRTUAL_TIME
   and progress == 0
   and background_work_count == 0:
  "idle in virtual mode: skip time forward"
  progress += advanceToNext()

"transfer pending actions to scheduler"
lock pending_action_queue_mutex
  while pending_queue not empty:
    (fn, name, type) = pending_queue.front()
    scheduler.enqueue(name, fn, type)
    pop from pending_queue
    progress += 1

if block and progress == 0:
  "block on IO"
  progress += io_context.run_one()

if mode == VIRTUAL_TIME:
  progress += background_work_count

→ progress
```

**Calls**: [`advanceToNow`](#virtualclockadvancetonow), [`advanceToNext`](#virtualclockadvancetonext), [`crankStep`](#helper-crankstep), REF: Scheduler::runOne, REF: Scheduler::enqueue

### VirtualClock::postAction

```
GUARD stopped                  → return
lock pending_action_queue_mutex
  was_empty = pending_queue.empty()
  push (fn, name, type) onto pending_queue

"If main thread saw empty queue before we
 enqueued, inject IO event to wake it up."
if was_empty:
  post no-op to io_context
```

### VirtualClock::getActionQueueSize

```
lock pending_action_queue_mutex
  pending = pending_queue.size()
→ pending + scheduler.size()
```

### VirtualClock::actionQueueIsOverloaded

```
→ scheduler.getOverloadedDuration() != 0
```

### VirtualClock::~VirtualClock

```
mDestructing = true
cancelAllEvents()
```

### VirtualClock::advanceToNow

```
GUARD destructing              → 0
ASSERT: thread is main
n = now()
to_dispatch = []
while events not empty and top.when <= n:
  append top to to_dispatch
  pop from events

"dispatch loop separate from pop loop so
 triggered events can't mutate the queue"
for each ev in to_dispatch:
  ev.trigger()
maybeSetRealtimer()
→ to_dispatch.size()
```

**Calls**: [`maybeSetRealtimer`](#virtualclockmaybesetrealtimer)

### VirtualClock::advanceToNext

```
GUARD destructing              → 0
ASSERT: mode == VIRTUAL_TIME
ASSERT: thread is main
GUARD events empty             → 0

next_event = next()
"jump forward in time if needed"
lock virtual_now_mutex
  if mVirtualNow < next_event:
    mVirtualNow = next_event
→ advanceToNow()
```

**Calls**: [`next`](#virtualclocknext), [`advanceToNow`](#virtualclockadvancetonow)

### VirtualClockEvent (constructor)

```
mCallback = callback
mTriggered = false
mWhen = when
mSeq = seq
```

### VirtualClockEvent::trigger

```
GUARD already triggered        → return
mTriggered = true
mCallback(success)
mCallback = null
```

### VirtualClockEvent::cancel

```
GUARD already triggered        → return
mTriggered = true
mCallback(operation_aborted)
mCallback = null
```

### VirtualClockEvent::operator<

"For priority queue: a timer is 'less than'
another if it occurs in the future (higher
expiry time). Sequence number breaks ties."

```
→ mWhen > other.when
  or (mWhen == other.when and mSeq > other.seq)
```

### VirtualTimer (constructor)

```
mClock = clock
mExpiryTime = clock.now()
mCancelled = false
mDeleting = false
```

### VirtualTimer::~VirtualTimer

```
mDeleting = true
cancel()
```

### VirtualTimer::cancel

```
GUARD already cancelled        → return
mCancelled = true
for each event in mEvents:
  event.cancel()
clock.flushCancelledEvents()
clear mEvents
```

**Calls**: [`VirtualClockEvent::cancel`](#virtualclockeventcancel), [`VirtualClock::flushCancelledEvents`](#virtualclockflushcancelledevents)

### VirtualTimer::expires_at

```
cancel()
mExpiryTime = t
mCancelled = false
```

**Calls**: [`cancel`](#virtualtimercancel)

### VirtualTimer::expires_from_now

```
cancel()
mExpiryTime = clock.now() + duration
mCancelled = false
```

**Calls**: [`cancel`](#virtualtimercancel)

### VirtualTimer::async_wait (single callback)

```
GUARD clock stopped            → return
GUARD cancelled                → return
ASSERT: not deleting
event = new VirtualClockEvent(
  expiry_time, seq, callback)
clock.enqueue(event)
append event to mEvents
```

**Calls**: [`VirtualClock::enqueue`](#virtualclockenqueue)

### VirtualTimer::async_wait (success + failure)

```
GUARD clock stopped            → return
GUARD cancelled                → return
ASSERT: not deleting
event = new VirtualClockEvent(
  expiry_time, seq, wrapper):
    wrapper(error):
      if error: onFailure(error)
      else: onSuccess()
clock.enqueue(event)
append event to mEvents
```

**Calls**: [`VirtualClock::enqueue`](#virtualclockenqueue)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~550   | ~280       |
| Functions     | 32     | 32         |
