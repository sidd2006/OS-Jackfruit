# Jackfruit: Linux Container Runtime

A C systems project that combines a multi-container supervisor, namespace-based process isolation, concurrent log collection, and a Linux kernel memory monitor.

![A two-second CPU workload writes progress through Jackfruit’s pipe reader and 16-slot queue to logs/alpha.log.](docs/preview.svg)

<details>
<summary>Replay the logger test on Linux without root access</summary>

This standalone test feeds the CPU workload into the reader and writer threads in [engine.c](boilerplate/engine.c). It exercises the log queue and file output. It does not start a container or load the kernel module.

Run from the repository root with a C compiler and POSIX threads.

```sh
(
  set -e
  demo="$(mktemp -d)"
  cp boilerplate/cpu_hog.c boilerplate/engine.c boilerplate/monitor_ioctl.h "$demo/"
  cd "$demo"
  cat > log_demo.c <<'EOF'
#define main jackfruit_main
#include "engine.c"
#undef main

int main(void) {
    supervisor_ctx_t ctx = {0};
    if (mkdir("logs", 0700) != 0 || bounded_buffer_init(&ctx.log_buffer)) return 1;
    if (pthread_create(&ctx.logger_thread, NULL, logging_thread, &ctx)) return 1;
    pipe_reader_args_t *r = calloc(1, sizeof *r);
    if (!r) return 1;
    r->read_fd = STDIN_FILENO;
    r->buffer = &ctx.log_buffer;
    strcpy(r->container_id, "alpha");
    pthread_t reader;
    if (pthread_create(&reader, NULL, pipe_reader_thread, r)) return 1;
    pthread_join(reader, NULL);
    bounded_buffer_begin_shutdown(&ctx.log_buffer);
    pthread_join(ctx.logger_thread, NULL);
    bounded_buffer_destroy(&ctx.log_buffer);
    return 0;
}
EOF
  cc -O2 cpu_hog.c -o cpu_hog
  cc -O2 -pthread log_demo.c -o log_demo
  ./cpu_hog 2 | ./log_demo
  cat logs/alpha.log
)
```

The last line should contain `cpu_hog done duration=2`. The accumulator depends on CPU speed and scheduling.

</details>

**Stack:** C · Linux namespaces · pthreads · UNIX domain sockets · kernel modules · Make

[Source](boilerplate) · [Project guide](project-guide.md) · [Companion final submission](https://github.com/sidd2006/OS-Jackfruit-FINAL)

## Engineering highlights

- PID, UTS, and mount namespaces with a separate root filesystem.
- A supervisor and CLI for starting, listing, inspecting, and stopping containers.
- Pipes and a bounded producer/consumer buffer for log collection.
- UNIX-domain-socket control requests.
- A kernel module for monitoring resident memory and applying soft/hard thresholds.
- CPU and I/O workloads for exploring scheduling behavior.

## Architecture

```mermaid
flowchart LR
    CLI[CLI client] -->|UNIX socket| S[Supervisor]
    S -->|clone and namespaces| C[Container process]
    C -->|stdout and stderr pipes| B[Bounded log buffer]
    B --> L[Logger]
    S -->|ioctl registration| M[Kernel memory monitor]
    M -->|RSS checks| C
```

## Build requirements

Use a Linux development VM with matching kernel headers and permission to load the module. The full runtime and module demonstrations require root.

```bash
git clone https://github.com/sidd2006/OS-Jackfruit.git
cd OS-Jackfruit
sudo apt update
sudo apt install -y build-essential linux-headers-$(uname -r) wget
```

Build the user-space targets without loading a kernel module:

```bash
make -C boilerplate ci
```

Build the runtime, static workload binaries, and module:

```bash
make -C boilerplate all
```

The full build requires a toolchain with static-link support for the workload binaries. The CI target uses dynamic linking and only checks the user-space build.

## Prepare the root filesystem

Run from the repository root:

```bash
cd boilerplate
mkdir -p rootfs-base
wget https://dl-cdn.alpinelinux.org/alpine/v3.20/releases/x86_64/alpine-minirootfs-3.20.3-x86_64.tar.gz
tar -xzf alpine-minirootfs-3.20.3-x86_64.tar.gz -C rootfs-base
cp -a rootfs-base rootfs-alpha
cp cpu_hog memory_hog io_pulse rootfs-alpha/
```

## Run a demonstration

Load the monitor and start the supervisor from `boilerplate/`:

```bash
sudo insmod monitor.ko
sudo ./engine supervisor ./rootfs-base
```

In another terminal, also inside `boilerplate/`:

```bash
sudo ./engine start alpha ./rootfs-alpha /cpu_hog --soft-mib 48 --hard-mib 80
sudo ./engine ps
sudo ./engine logs alpha
sudo ./engine stop alpha
```

The CLI also provides `run` and a `--nice` option. Inspect the usage output in [engine.c](boilerplate/engine.c) and the [project guide](project-guide.md) for the full interface.

Stop the supervisor with Ctrl+C, then unload the module:

```bash
sudo rmmod monitor
```

## Repository guide

| File | Purpose |
| --- | --- |
| [engine.c](boilerplate/engine.c) | Supervisor, CLI, isolation, IPC, and logging |
| [monitor.c](boilerplate/monitor.c) | Kernel memory-monitor implementation |
| [monitor_ioctl.h](boilerplate/monitor_ioctl.h) | User/kernel interface |
| [cpu_hog.c](boilerplate/cpu_hog.c) | CPU workload |
| [memory_hog.c](boilerplate/memory_hog.c) | Memory-pressure workload |
| [io_pulse.c](boilerplate/io_pulse.c) | I/O-oriented workload |
| [environment-check.sh](boilerplate/environment-check.sh) | Environment inspection helper |

## Scope and tradeoffs

This educational runtime runs trusted workloads. It shares the host kernel and network stack and uses `chroot`; it is not a hardened sandbox. Nice values influence scheduling priority rather than enforcing CPU quotas. The memory monitor samples RSS rather than providing comprehensive cgroup-style resource accounting.

## Team

Siddhant Khurdiya (PES1UG24AM275) and Shubham Dattatraya Bhat (PES1UG24AM273). The repository retains the course project scaffold and guide.
