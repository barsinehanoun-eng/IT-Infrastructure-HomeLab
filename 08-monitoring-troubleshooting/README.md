# Linux System Monitoring and Troubleshooting

## Overview

This section documents basic Linux system monitoring exercises performed on Ubuntu 24.04 LTS.

The goal is to understand system resource usage and identify processes that consume CPU and memory.

## 1. Monitoring System Resources with top

Command:

```bash
top
```

Monitored system resources:

- CPU usage
- Memory usage
- Swap usage
- Running processes

Important CPU values:

- `us`: CPU time used by user processes.
- `sy`: CPU time used by the system.
- `id`: CPU idle time.

## 2. Checking Memory Usage

Command:

```bash
free -h
```

Important memory values:

- `total`: Total physical memory.
- `used`: Used memory.
- `free`: Unused memory.
- `buff/cache`: Memory used for buffers and cache.
- `available`: Estimated memory available for applications.

Swap provides additional virtual memory space on disk when needed.

However, swap is significantly slower than physical RAM.

## 3. Identifying Memory-Intensive Processes

Command:

```bash
ps aux --sort=-%mem | head
```

Important columns:

- `USER`: Process owner.
- `PID`: Process ID.
- `%CPU`: CPU usage percentage.
- `%MEM`: Memory usage percentage.
- `VSZ`: Virtual memory size.
- `RSS`: Resident memory size.
- `COMMAND`: Process command.

## 4. Practical Observations

During the exercises:

- CPU usage was low.
- Approximately 3.0 GiB of memory was available.
- Swap usage was approximately 563 MiB.
- Firefox appeared multiple times because it uses a multi-process architecture.

## 5. Conclusion

Linux system monitoring helps administrators identify resource-intensive processes and investigate potential performance problems.

These basic commands are useful for IT support and troubleshooting tasks.

## Project Status

## Project Status

Completed – Basic Linux system monitoring exercises.
