# Webserver

A lightweight, multi-threaded HTTP server for Linux, written in C++ on top of raw POSIX sockets, `epoll` and `pthreads`. It serves static files from a resource directory over HTTP/1.1.

## Features

- **I/O multiplexing with `epoll`**: non-blocking sockets in edge-triggered mode (`EPOLLET`), with `EPOLLONESHOT` so that each connection is handled by only one thread at a time.
- **Simulated Proactor pattern**: the main thread accepts connections and performs socket reads/writes; parsed requests are handed to a worker pool.
- **Thread pool**: a template `threadpool<T>` built on `pthreads`, with a mutex-protected request queue and a POSIX semaphore for signalling (default: 8 threads, queue of up to 10,000 requests).
- **HTTP parsing with finite state machines**: a main state machine (request line → headers → body) driven by a line-level state machine.
- **Efficient static file responses**: requested files are mapped into memory with `mmap` and sent together with the response header using scatter/gather `writev`.
- **Keep-alive support**: honours the `Connection: keep-alive` request header.
- **Robustness**: `SIGPIPE` is ignored, and connections are closed on `EPOLLRDHUP`/`EPOLLHUP`/`EPOLLERR`.

The `noactive/` directory contains a standalone prototype for closing inactive connections: an ascending, sorted timer list driven by `SIGALRM`, with signals passed to the event loop through a pipe so that signals and I/O are handled in one place (unified event source).

## Architecture

```
               ┌──────────── main thread ─────────────┐
 client ─────► │ epoll_wait ─► accept / read / write  │
               └──────────────────┬───────────────────┘
                                  │ append(http_conn*)
                                  ▼
                        ┌───────────────────┐
                        │  request queue    │  (mutex + semaphore)
                        └─────────┬─────────┘
                                  ▼
                 worker threads: parse request ─► build response
                                  │
                                  ▼
                 re-arm EPOLLOUT ─► main thread writes with writev
```

## Project structure

| File | Purpose |
|---|---|
| `main.cpp` | Sets up the listening socket and `epoll`, runs the event loop and dispatches work to the thread pool |
| `http_conn.h/.cpp` | Per-connection state: reading, HTTP parsing, response building and writing |
| `threadpool.h` | Generic thread pool with a request queue |
| `locker.h` | RAII-style wrappers for mutex, condition variable and semaphore |
| `noactive/` | Timer-list prototype for removing inactive connections |
| `resources/` | Sample static site served by the server |

## Build and run

Requirements: Linux, g++ (C++11 or later).

```bash
g++ *.cpp -pthread -o server
./server 10000          # port number
```

Then open `http://<server-ip>:10000/index.html` in a browser.

Note: the site root is set by `doc_root` at the top of `http_conn.cpp`. Change it to the absolute path of your local `resources/` directory before building.

## Limitations

- Only `GET` requests are handled.
- Static files only; no CGI or dynamic content.
- The inactive-connection timer in `noactive/` has not yet been merged into the main server.

## Acknowledgements

Written while studying Linux high-performance server programming; the overall design follows the classic `epoll` + thread-pool server described in *Linux 高性能服务器编程* (游双).
