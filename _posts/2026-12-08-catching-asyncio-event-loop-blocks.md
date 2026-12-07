---
layout: post
date: 2026-12-08
title: Catching a blocking call in asyncio while it's still running
subtitle: Python and native stack sampling during event loop stalls
tags: [python, asyncio, debugging]
mermaid: true
---

I ran into this at work, in a project with a large data-science stack:
compiling large SQL queries was blocking the event loop.

I created [asyncio-block-detector][repo] to inspect the loop's stack while
the blocking call was still running.

## Start with debug mode

```python
import asyncio
import time


def library_call() -> None:
    time.sleep(1)


async def main() -> None:
    library_call()
    await asyncio.sleep(0.01)


asyncio.run(main(), debug=True)
```

This prints:

```text
Executing <Task pending name='Task-1'
  coro=<main() running at
    /Users/timofeiivankov/Desktop/asyncio-blocking/debug_example.py:11>
  wait_for=<Future pending cb=[Task.task_wakeup()]
    created at
      /opt/homebrew/Cellar/python@3.14/3.14.6/Frameworks/Python.framework/Versions/3.14/lib/python3.14/asyncio/base_events.py:459>
  cb=[_run_until_complete_cb() at
    /opt/homebrew/Cellar/python@3.14/3.14.6/Frameworks/Python.framework/Versions/3.14/lib/python3.14/asyncio/base_events.py:181]
  created at
    /opt/homebrew/Cellar/python@3.14/3.14.6/Frameworks/Python.framework/Versions/3.14/lib/python3.14/asyncio/runners.py:110>
took 1.007 seconds
```

The warning points at line 11, `await asyncio.sleep(0.01)`. That's where
`main` suspended after spending a second inside `library_call()`. The 10 ms
sleep itself isn't part of the 1.007 seconds.

By default, [debug mode][debug-docs] logs callbacks taking longer than
100 ms (configurable through `loop.slow_callback_duration`). For a task,
one callback is one step: it runs until the task suspends or finishes. The
loop times the call to `handle._run()` and formats the task only after it
returns.

By then `library_call()` and `time.sleep()` have returned, and their frames
are gone. With several library calls before the `await`, you'd still have to
work out which one blocked and where inside it the time went.
If the callback never returns, this warning never arrives.

## Sample from another thread

A heartbeat on the event loop and a monitor in another thread share a
deadline, protected by a lock. When the loop gets stuck, the heartbeat
stops updating it, but the monitor can still inspect the loop's stack.

```mermaid
flowchart LR
    subgraph loop[Event loop thread]
        direction TB
        heartbeat("Heartbeat<br/>loop.call_later(interval)"):::loopNode
        blocked("Blocking call<br/>Heartbeat cannot run"):::blockedNode
        heartbeat ~~~ blocked
    end

    deadline["Shared deadline<br/>monotonic() + interval<br/>Protected by a lock"]:::sharedNode

    subgraph monitor[Monitor thread]
        direction TB
        check("Check every interval<br/>now - deadline"):::monitorNode
        capture("Capture Python stack<br/>sys._current_frames()"):::monitorNode
        report("Log report / save error"):::monitorNode
        check -->|lateness > threshold| capture
        capture -->|report| report
    end

    loop -->|update| deadline
    deadline -->|read| monitor
    loop -.-|stack sampling: no loop callback| monitor

    classDef loopNode fill:#FFFFFF,stroke:#008AFF,color:#404040,stroke-width:1.5px
    classDef monitorNode fill:#FFFFFF,stroke:#0085A1,color:#404040,stroke-width:1.5px
    classDef sharedNode fill:#F8F8F8,stroke:#777777,color:#404040,stroke-width:1.5px
    classDef blockedNode fill:#F4DDDB,stroke:#C0392B,color:#404040,stroke-width:1.5px
    style loop fill:#F8F8F8,stroke:#DDDDDD,stroke-width:1px
    style monitor fill:#F8F8F8,stroke:#DDDDDD,stroke-width:1px
```

Both run every `threshold / 2` seconds. Each heartbeat, scheduled through
`loop.call_later`, advances the deadline using `time.monotonic()`.
The monitor checks:

```python
lateness = time.monotonic() - self._deadline
```

If lateness exceeds the threshold, `sys._current_frames()` gives us the
Python frame for the loop thread (identified during setup with
`threading.get_ident()`):

```python
frame = sys._current_frames().get(self._loop_thread_id)
```

The monitor walks `frame.f_back` to build a `StackSummary`.

This example requires Python 3.11 or newer, with `block_detector.py` and
`native_stack.py` from the repository alongside it:

```python
import asyncio
import time

from block_detector import LoopBlockDetector


async def foo() -> None:
    time.sleep(1)
    await asyncio.sleep(1)


async def main() -> None:
    async with LoopBlockDetector(threshold=0.1, action="raise"):
        await foo()


if __name__ == "__main__":
    asyncio.run(main())
```

The report included this:

```text
[EventLoopDelay] Heartbeat lateness at observation: 0.111s (threshold: 0.1s).

Event loop thread stack at observation:
  File "/Users/timofeiivankov/Desktop/asyncio-blocking/example.py",
       line 18, in <module>
    asyncio.run(main())
  File "/opt/homebrew/Cellar/python@3.14/3.14.6/Frameworks/Python.framework/Versions/3.14/lib/python3.14/asyncio/runners.py",
       line 205, in run
    return runner.run(main)
  File "/opt/homebrew/Cellar/python@3.14/3.14.6/Frameworks/Python.framework/Versions/3.14/lib/python3.14/asyncio/runners.py",
       line 128, in run
    return self._loop.run_until_complete(task)
  File "/opt/homebrew/Cellar/python@3.14/3.14.6/Frameworks/Python.framework/Versions/3.14/lib/python3.14/asyncio/base_events.py",
       line 706, in run_until_complete
    self.run_forever()
  File "/opt/homebrew/Cellar/python@3.14/3.14.6/Frameworks/Python.framework/Versions/3.14/lib/python3.14/asyncio/base_events.py",
       line 677, in run_forever
    self._run_once()
  File "/opt/homebrew/Cellar/python@3.14/3.14.6/Frameworks/Python.framework/Versions/3.14/lib/python3.14/asyncio/base_events.py",
       line 2056, in _run_once
    handle._run()
  File "/opt/homebrew/Cellar/python@3.14/3.14.6/Frameworks/Python.framework/Versions/3.14/lib/python3.14/asyncio/events.py",
       line 94, in _run
    self._context.run(self._callback, *self._args)
  File "/Users/timofeiivankov/Desktop/asyncio-blocking/example.py",
       line 14, in main
    await foo()
  File "/Users/timofeiivankov/Desktop/asyncio-blocking/example.py",
       line 8, in foo
    time.sleep(1)
```

With `action="raise"`, the detector saves the first report and raises
`LoopBlockedError` on normal context exit. It does not interrupt the blocking
call. The default, `action="log"`, emits a warning from the monitor instead.

The 0.111s is the lateness at the moment of the check, while the
one-second sleep was still running.

## Native stacks from a separate process

A Python stack can point to `torch.linalg.svd` without showing any of the
numerical code below it:

```python
import asyncio

import torch

from block_detector import LoopBlockDetector


async def main() -> None:
    matrix = torch.randn(2048, 2048, device="cpu")
    async with LoopBlockDetector(threshold=0.1, action="raise", native_stack=True):
        torch.linalg.svd(matrix, full_matrices=False)
        await asyncio.sleep(1)


if __name__ == "__main__":
    asyncio.run(main())
```

The SVD call here releases the GIL. A separate process can also capture a
native stack while a call holds it, though the report won't reach Python
until the GIL is released.

```mermaid
flowchart LR
    subgraph loop[Event loop thread]
        direction TB
        heartbeat("Heartbeat"):::loopNode
        deadline("Update deadline<br/>in shared memory"):::sharedNode
        heartbeat -->|write| deadline
    end

    subgraph native[Native monitor process]
        direction TB
        check("Check lateness<br/>Independent of application GIL"):::nativeNode
        tool("Run sample / GDB / LLDB<br/>Capture loop native stack"):::nativeNode
        check -->|lateness > threshold| tool
    end

    subgraph python[Python monitor thread]
        direction TB
        collector("Collect native report<br/>Sample Python stack"):::monitorNode
        report("Log report / save error"):::monitorNode
        collector -->|report| report
    end

    loop -->|read shared deadline| native
    native -->|report file| python

    classDef loopNode fill:#FFFFFF,stroke:#008AFF,color:#404040,stroke-width:1.5px
    classDef sharedNode fill:#F8F8F8,stroke:#777777,color:#404040,stroke-width:1.5px
    classDef nativeNode fill:#EAEAEA,stroke:#777777,color:#404040,stroke-width:1.5px
    classDef monitorNode fill:#FFFFFF,stroke:#0085A1,color:#404040,stroke-width:1.5px
    style loop fill:#F8F8F8,stroke:#DDDDDD,stroke-width:1px
    style native fill:#F8F8F8,stroke:#DDDDDD,stroke-width:1px
    style python fill:#F8F8F8,stroke:#DDDDDD,stroke-width:1px
```

On macOS with PyTorch 2.15.0, this produced the following [report][full-stack]:

```text
Traceback (most recent call last):
  File "/Users/timofeiivankov/Desktop/asyncio-blocking/torch_example.py",
       line 16, in <module>
    asyncio.run(main())
    ~~~~~~~~~~~^^^^^^^^
  File "/opt/homebrew/Cellar/python@3.14/3.14.6/Frameworks/Python.framework/Versions/3.14/lib/python3.14/asyncio/runners.py",
       line 205, in run
    return runner.run(main)
           ~~~~~~~~~~^^^^^^
  File "/opt/homebrew/Cellar/python@3.14/3.14.6/Frameworks/Python.framework/Versions/3.14/lib/python3.14/asyncio/runners.py",
       line 128, in run
    return self._loop.run_until_complete(task)
           ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^
  File "/opt/homebrew/Cellar/python@3.14/3.14.6/Frameworks/Python.framework/Versions/3.14/lib/python3.14/asyncio/base_events.py",
       line 719, in run_until_complete
    return future.result()
           ~~~~~~~~~~~~~^^
  File "/Users/timofeiivankov/Desktop/asyncio-blocking/torch_example.py",
       line 10, in main
    async with LoopBlockDetector(threshold=0.1, action="raise", native_stack=True):
               ~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/timofeiivankov/Desktop/asyncio-blocking/block_detector.py",
       line 201, in __aexit__
    await self.stop()
  File "/Users/timofeiivankov/Desktop/asyncio-blocking/block_detector.py",
       line 127, in stop
    raise LoopBlockedError(self._error)
block_detector.LoopBlockedError: [EventLoopDelay] Heartbeat lateness at observation: 0.102s (threshold: 0.1s).

Event loop native stack:
  ...
  torch::autograd::THPVariable_linalg_svd(...)
    ...
    at::native::linalg_svd(...)
      ...
      at::native::(anonymous namespace)::svd_kernel(...)
        at::native::lapackSvd<float, float>(...)
          SGESDD       (libLAPACK.dylib)
            SGEBRD     (libLAPACK.dylib)
              SLABRD   (libLAPACK.dylib)
                SGEMV  (libBLAS.dylib)
                  cblas_sgemv
                    ...

Python stack at report collection:
  File "/Users/timofeiivankov/Desktop/asyncio-blocking/torch_example.py",
       line 16, in <module>
    asyncio.run(main())
  File "/opt/homebrew/Cellar/python@3.14/3.14.6/Frameworks/Python.framework/Versions/3.14/lib/python3.14/asyncio/runners.py",
       line 205, in run
    return runner.run(main)
  File "/opt/homebrew/Cellar/python@3.14/3.14.6/Frameworks/Python.framework/Versions/3.14/lib/python3.14/asyncio/runners.py",
       line 128, in run
    return self._loop.run_until_complete(task)
  File "/opt/homebrew/Cellar/python@3.14/3.14.6/Frameworks/Python.framework/Versions/3.14/lib/python3.14/asyncio/base_events.py",
       line 706, in run_until_complete
    self.run_forever()
  File "/opt/homebrew/Cellar/python@3.14/3.14.6/Frameworks/Python.framework/Versions/3.14/lib/python3.14/asyncio/base_events.py",
       line 677, in run_forever
    self._run_once()
  File "/opt/homebrew/Cellar/python@3.14/3.14.6/Frameworks/Python.framework/Versions/3.14/lib/python3.14/asyncio/base_events.py",
       line 2056, in _run_once
    handle._run()
  File "/opt/homebrew/Cellar/python@3.14/3.14.6/Frameworks/Python.framework/Versions/3.14/lib/python3.14/asyncio/events.py",
       line 94, in _run
    self._context.run(self._callback, *self._args)
  File "/Users/timofeiivankov/Desktop/asyncio-blocking/torch_example.py",
       line 11, in main
    torch.linalg.svd(matrix, full_matrices=False)
```

## What one sample can tell us

The detector takes at most one sample per missed heartbeat. If a queue of short
callbacks delays the heartbeat, the sampled callback may account for only
a small part of that delay. The loop can also move on between the deadline
check and the capture.

A single stack doesn't establish which call caused the whole delay.
For my SQL issue, though, it was enough to locate the blocking query
compilation in the dependency stack.

[repo]: https://github.com/deadlovelll/asyncio-block-detector
[full-stack]: https://github.com/deadlovelll/asyncio-block-detector/blob/36af01954a69538b9fd5bd8dcc6bac916eb3f637/examples/torch-svd-stack.txt
[debug-docs]: https://docs.python.org/3/library/asyncio-dev.html#debug-mode
