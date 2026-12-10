# Velmatics launchd

Velmatics `launchd` is a Linux daemon responsible for starting and supervising statically registered Velmatics applications. It runs in the foreground under `systemd`; `systemd` supervises the daemon, while `launchd` supervises its child applications.

## Current implementation

- Linux `epoll` event loop and `signalfd` handling for `SIGTERM` and `SIGINT`.
- Child process monitoring with `pidfd_open()` and `epoll`.
- Application startup through `fork()` and `execve()` with a close-on-exec error pipe.
- Child signal-state, standard-I/O, working-directory, credentials, and file-descriptor setup.
- Automatic restart after a child exits and graceful daemon shutdown.
- A statically registered `miu` application from the `Velmatics/miu` repository.

`miu` is expected at `/home/kisukim/Velmatics/miu-build/miu`, with `/home/kisukim/Velmatics/miu` as its working directory. Its standard output and standard error are inherited from `launchd`, so output is visible through the daemon's output destination (for example, the systemd journal).

## Build the application and daemon

Build `miu` first, then build `launchd`:

```sh
cmake -S /home/kisukim/Velmatics/miu -B /home/kisukim/Velmatics/miu-build
cmake --build /home/kisukim/Velmatics/miu-build

cmake -S . -B build
cmake --build build
```

The `launchd` host must use the same absolute paths configured in `src/main.c`, and must run on Linux 5.3 or newer with `pidfd_open()` support.

## Run

```sh
./build/launchd
```

`launchd` starts `miu` immediately. `miu` prints `miu` followed by a newline every 100 milliseconds until `launchd` shuts it down. If `miu` exits unexpectedly, `launchd` schedules it for automatic restart using the current provisional fixed 5-second delay.

## Implementation notes

- The restart timer currently uses a **provisional fixed 5-second delay** (`RESTART_DELAY_MS`); the final restart policy remains open for design discussion.
- The child setup supports direct `setgid()` and `setuid()` transitions when configured. Supplementary-group initialization and non-root privilege policy remain future work.
- A `NULL` standard-I/O path inherits the corresponding daemon stream. `miu` inherits stdout and stderr and receives `/dev/null` as stdin.
- IPC and runtime configuration-file parsing are not implemented.

See [ARCHITECTURE.md](ARCHITECTURE.md) for the design and remaining decisions.
