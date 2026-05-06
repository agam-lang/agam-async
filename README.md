# agam-async

> Async runtime and structured concurrency for Agam — io_uring, IOCP, kqueue.

[![CI](https://github.com/agam-lang/agam-async/actions/workflows/ci.yml/badge.svg)](https://github.com/agam-lang/agam-async/actions)
[![License: MIT/Apache-2.0](https://img.shields.io/badge/license-MIT%2FApache--2.0-blue.svg)](LICENSE)

## Overview

`agam-async` is Agam's async runtime — the equivalent of Python's `asyncio` + `trio` with the performance of Rust's `tokio`. Provides structured concurrency, work-stealing task scheduling, and platform-optimized I/O.

## Features

- **Structured Concurrency** — Nursery/task-group scoping (like Trio)
- **Work-Stealing Scheduler** — Multi-threaded task execution
- **Platform I/O** — io_uring (Linux), IOCP (Windows), kqueue (macOS)
- **Timers** — High-resolution timers and timeouts
- **Channels** — MPSC, broadcast, oneshot, watch channels
- **Synchronization** — Mutex, RwLock, Semaphore, Barrier (async-aware)
- **Cancellation** — Cooperative cancellation with cancel scopes
- **Signals** — OS signal handling (SIGINT, SIGTERM)

## Quick Start

```agam
import async

fn main():
    async.run(app)

async fn app():
    # Structured concurrency — all tasks complete or cancel together
    async.group(fn(g):
        g.spawn(fetch_data("https://api1.example.com"))
        g.spawn(fetch_data("https://api2.example.com"))
        g.spawn(fetch_data("https://api3.example.com"))
    )

    # Channels
    let (tx, rx) = async.channel(100)
    async.spawn(producer(tx))
    async.spawn(consumer(rx))

    # Timeout
    let result = async.timeout(5.seconds(), slow_operation())
    match result:
        .Ok(value) => print(value)
        .Err(.Timeout) => print("Operation timed out")

async fn fetch_data(url: str) -> str:
    let resp = await http.get(url)
    return resp.text()
```

## Architecture

- **Reactor** — Single event loop per thread, platform-native I/O
- **Scheduler** — Work-stealing across OS threads
- **Tasks** — Lightweight green threads (~2KB stack)

## License

MIT / Apache 2.0
