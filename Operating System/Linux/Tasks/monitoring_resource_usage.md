# Monitoring Resource Usage

An rclone dry run does not transfer file contents, but it still scans source and destination directories and checks metadata. Resource use depends largely on the number of files and directories. When CIFS and Ceph are mounted over the network, metadata checks also generate network requests and storage I/O.

Run these commands in a second SSH session while rclone is running.

## Monitor Available Memory

```bash
# Refresh the system memory summary every two seconds.
watch -n 2 free -h
```

## Monitor CPU, Memory, and Swap

```bash
# Refresh CPU, memory, and swap statistics every two seconds.
vmstat 2
```

In the `vmstat` output, sustained nonzero `si` or `so` values indicate swap activity.
For a short, repeatable health check, run `vmstat 5 6`; ignore its first data row,
which reports averages since boot. Watch `r` (processes waiting for CPU), `b`
(processes blocked on I/O), `si`/`so` (swap activity), `us`/`sy` (user/kernel
CPU), `id` (idle CPU), and `wa` (I/O wait). Persistent run-queue or blocked
processes, swap activity, high CPU use, or high I/O wait merit investigation.

Also capture the load averages and memory available to the whole server:

```bash
uptime
free -h
```

In `free -h`, use the `available` column and check swap usage; rclone's memory
percentage alone does not show whether the server is under memory pressure.

## Monitor rclone Processes

```bash
# Show CPU, memory, and elapsed time for running rclone processes.
ps -C rclone -o pid,pcpu,pmem,rss,etime,cmd
```

For one process, replace `3867982` below with its current PID:

```bash
top -p 3867982
watch -n 5 'ps -p 3867982 -o pid,%cpu,%mem,rss,etime'
```

Interpret process values in the context of the whole server. For example, a
sample showing PID `3867982`, 112% CPU, 16.2% memory, 283,492 KiB RSS
(about 277 MiB), and 8 minutes 23 seconds elapsed is not by itself evidence
of a problem. The PID and readings are only an example and will change.

Linux reports process CPU as a percentage of one logical CPU, so a process can
exceed 100% when using multiple CPUs. On a four-logical-CPU server, 112% is
about 28% of the machine's theoretical 400% CPU capacity, leaving about 288%
for other work. `ps` CPU percentage is an average over the process lifetime,
not an instantaneous reading. Use `top` or repeated `ps` samples to see how
usage changes. The example's 16.2% memory corresponds to about 277 MiB resident
memory; assess that alongside system-wide available memory and swap.

If running an actual copy, `--transfers 2` and `--checkers 2` are conservative
starting settings. They do not guarantee low impact: monitor network use,
storage I/O, and DHCP responsiveness as well as CPU and memory.

```bash
# Open an interactive resource view for running rclone processes.
pids=$(pgrep -d ',' -x rclone)
if [ -n "$pids" ]; then
    top -p "$pids"
else
    printf '%s\n' "No rclone process is running."
fi
```

## Monitor Log Growth

```bash
# Refresh the dry-run log size every ten seconds.
watch -n 10 'du -h "$HOME/rclone_dry_run.log"'
```

Large file counts can produce substantial logs, so check available disk space if the log grows quickly.

## Suggested Initial Thresholds

These are conservative guidelines, not guaranteed safe limits. Prioritize DHCP service performance over completing a file scan.

| Metric | Healthy | Investigate | Consider stopping |
| --- | --- | --- | --- |No, those numbers are **not necessarily bad**, but I would monitor the memory usage and overall server load, particularly because this is a DHCP server performing other duties.

## **1. Breakdown of the current resource usage**

| Metric       | Current value         | Assessment                    |
| ------------ | --------------------- | ----------------------------- |
| PID          | 3867982               | Process identifier            |
| CPU          | 112%                  | Reasonable on a 4-core server |
| Memory       | 16.2%                 | Worth monitoring              |
| RSS          | 283,492 KiB (277 MiB) | Moderate memory consumption   |
| Elapsed time | 8 min 23 sec          | Normal                        |
| Transfers    | 2                     | Conservative                  |
| Checkers     | 2                     | Conservative                  |

## **2. Is 112% CPU usage bad?**

Linux measures process CPU usage relative to a single logical CPU. Therefore, a process can exceed 100% when it uses multiple CPUs.

Since your DHCP server has four logical CPUs, its theoretical maximum is 400%.

Rclone's share of total CPU capacity

# **28%**

0%

100% (all 4 CPUs)

Rclone CPU consumption

**112%**

Total server CPU capacity

**400%**

Remaining capacity before other processes

**288%**

Also, if this output came from `ps`, the CPU percentage represents average CPU usage over the process's lifetime, rather than instantaneous usage.

## **3. Is 16.2% memory usage bad?**

Rclone is currently using approximately 277 MiB of resident physical memory.

This is not particularly high for rclone, but it is worth monitoring on a server with limited RAM.

The more important metric is how much memory remains available across the entire server.

Run:

```
free -h
```

Pay particular attention to the `available` column and swap usage.

## **4. Check the overall server health**

I recommend running:

```
vmstat 5
```

This displays server resource usage every five seconds.

| Column | Meaning                   | Potential concern          |
| ------ | ------------------------- | -------------------------- |
| `r`    | Processes waiting for CPU | Consistently above 4       |
| `b`    | Processes blocked on I/O  | Persistently elevated      |
| `si`   | Memory swapped in         | Sustained nonzero activity |
| `so`   | Memory swapped out        | Sustained nonzero activity |
| `us`   | User CPU usage            | Consistently high          |
| `sy`   | Kernel CPU usage          | Consistently high          |
| `id`   | Idle CPU percentage       | Consistently near 0%       |
| `wa`   | CPU waiting for I/O       | Sustained high values      |

Ignore the first row of `vmstat`, as it represents averages since system boot.

## **5. Monitor the rclone process specifically**

```
top -p 3867982
```

Or:

```
watch -n 5 'ps -p 3867982 -o pid,%cpu,%mem,rss,etime'
```

## **6. When should you be concerned?**

These are approximate monitoring guidelines, not hard limits.

| Metric              | Comfortable | Monitor closely | Concerning if sustained |
| ------------------- | ----------- | --------------- | ----------------------- |
| Overall CPU usage   | Below 60%   | 60–85%          | Above 85%               |
| Available RAM       | Above 30%   | 15–30%          | Below 10%               |
| I/O wait            | Below 10%   | 10–25%          | Above 25%               |
| Swap activity       | None        | Occasional      | Continuous              |
| DHCP responsiveness | Normal      | Slight delays   | Service degradation     |

**My recommendation:** Keep running rclone with `--transfers 2` and `--checkers 2` for now. Nothing in the process output alone suggests that you need to stop it.

Since you are copying between CIFS and CephFS through the DHCP server, I would be more concerned about sustained memory pressure, network saturation and I/O wait than the 112% process CPU usage.

Run the following and share the output for a more accurate assessment:

```
free -h
uptime
vmstat 5 6
```

The current process statistics alone are insufficient to determine whether rclone is negatively affecting the DHCP server's other services.No, those numbers are **not necessarily bad**, but I would monitor the memory usage and overall server load, particularly because this is a DHCP server performing other duties.

## **1. Breakdown of the current resource usage**

| Metric       | Current value         | Assessment                    |
| ------------ | --------------------- | ----------------------------- |
| PID          | 3867982               | Process identifier            |
| CPU          | 112%                  | Reasonable on a 4-core server |
| Memory       | 16.2%                 | Worth monitoring              |
| RSS          | 283,492 KiB (277 MiB) | Moderate memory consumption   |
| Elapsed time | 8 min 23 sec          | Normal                        |
| Transfers    | 2                     | Conservative                  |
| Checkers     | 2                     | Conservative                  |

## **2. Is 112% CPU usage bad?**

Linux measures process CPU usage relative to a single logical CPU. Therefore, a process can exceed 100% when it uses multiple CPUs.

Since your DHCP server has four logical CPUs, its theoretical maximum is 400%.

Rclone's share of total CPU capacity

# **28%**

0%

100% (all 4 CPUs)

Rclone CPU consumption

**112%**

Total server CPU capacity

**400%**

Remaining capacity before other processes

**288%**

Also, if this output came from `ps`, the CPU percentage represents average CPU usage over the process's lifetime, rather than instantaneous usage.

## **3. Is 16.2% memory usage bad?**

Rclone is currently using approximately 277 MiB of resident physical memory.

This is not particularly high for rclone, but it is worth monitoring on a server with limited RAM.

The more important metric is how much memory remains available across the entire server.

Run:

```
free -h
```

Pay particular attention to the `available` column and swap usage.

## **4. Check the overall server health**

I recommend running:

```
vmstat 5
```

This displays server resource usage every five seconds.

| Column | Meaning                   | Potential concern          |
| ------ | ------------------------- | -------------------------- |
| `r`    | Processes waiting for CPU | Consistently above 4       |
| `b`    | Processes blocked on I/O  | Persistently elevated      |
| `si`   | Memory swapped in         | Sustained nonzero activity |
| `so`   | Memory swapped out        | Sustained nonzero activity |
| `us`   | User CPU usage            | Consistently high          |
| `sy`   | Kernel CPU usage          | Consistently high          |
| `id`   | Idle CPU percentage       | Consistently near 0%       |
| `wa`   | CPU waiting for I/O       | Sustained high values      |

Ignore the first row of `vmstat`, as it represents averages since system boot.

## **5. Monitor the rclone process specifically**

```
top -p 3867982
```

Or:

```
watch -n 5 'ps -p 3867982 -o pid,%cpu,%mem,rss,etime'
```

## **6. When should you be concerned?**

These are approximate monitoring guidelines, not hard limits.

| Metric              | Comfortable | Monitor closely | Concerning if sustained |
| ------------------- | ----------- | --------------- | ----------------------- |
| Overall CPU usage   | Below 60%   | 60–85%          | Above 85%               |
| Available RAM       | Above 30%   | 15–30%          | Below 10%               |
| I/O wait            | Below 10%   | 10–25%          | Above 25%               |
| Swap activity       | None        | Occasional      | Continuous              |
| DHCP responsiveness | Normal      | Slight delays   | Service degradation     |

**My recommendation:** Keep running rclone with `--transfers 2` and `--checkers 2` for now. Nothing in the process output alone suggests that you need to stop it.

Since you are copying between CIFS and CephFS through the DHCP server, I would be more concerned about sustained memory pressure, network saturation and I/O wait than the 112% process CPU usage.

Run the following and share the output for a more accurate assessment:

```
free -h
uptime
vmstat 5 6
```

The current process statistics alone are insufficient to determine whether rclone is negatively affecting the DHCP server's other services.No, those numbers are **not necessarily bad**, but I would monitor the memory usage and overall server load, particularly because this is a DHCP server performing other duties.

## **1. Breakdown of the current resource usage**

| Metric       | Current value         | Assessment                    |
| ------------ | --------------------- | ----------------------------- |
| PID          | 3867982               | Process identifier            |
| CPU          | 112%                  | Reasonable on a 4-core server |
| Memory       | 16.2%                 | Worth monitoring              |
| RSS          | 283,492 KiB (277 MiB) | Moderate memory consumption   |
| Elapsed time | 8 min 23 sec          | Normal                        |
| Transfers    | 2                     | Conservative                  |
| Checkers     | 2                     | Conservative                  |

## **2. Is 112% CPU usage bad?**

Linux measures process CPU usage relative to a single logical CPU. Therefore, a process can exceed 100% when it uses multiple CPUs.

Since your DHCP server has four logical CPUs, its theoretical maximum is 400%.

Rclone's share of total CPU capacity

# **28%**

0%

100% (all 4 CPUs)

Rclone CPU consumption

**112%**

Total server CPU capacity

**400%**

Remaining capacity before other processes

**288%**

Also, if this output came from `ps`, the CPU percentage represents average CPU usage over the process's lifetime, rather than instantaneous usage.

## **3. Is 16.2% memory usage bad?**

Rclone is currently using approximately 277 MiB of resident physical memory.

This is not particularly high for rclone, but it is worth monitoring on a server with limited RAM.

The more important metric is how much memory remains available across the entire server.

Run:

```
free -h
```

Pay particular attention to the `available` column and swap usage.

## **4. Check the overall server health**

I recommend running:

```
vmstat 5
```

This displays server resource usage every five seconds.

| Column | Meaning                   | Potential concern          |
| ------ | ------------------------- | -------------------------- |
| `r`    | Processes waiting for CPU | Consistently above 4       |
| `b`    | Processes blocked on I/O  | Persistently elevated      |
| `si`   | Memory swapped in         | Sustained nonzero activity |
| `so`   | Memory swapped out        | Sustained nonzero activity |
| `us`   | User CPU usage            | Consistently high          |
| `sy`   | Kernel CPU usage          | Consistently high          |
| `id`   | Idle CPU percentage       | Consistently near 0%       |
| `wa`   | CPU waiting for I/O       | Sustained high values      |

Ignore the first row of `vmstat`, as it represents averages since system boot.

## **5. Monitor the rclone process specifically**

```
top -p 3867982
```

Or:

```
watch -n 5 'ps -p 3867982 -o pid,%cpu,%mem,rss,etime'
```

## **6. When should you be concerned?**

These are approximate monitoring guidelines, not hard limits.

| Metric              | Comfortable | Monitor closely | Concerning if sustained |
| ------------------- | ----------- | --------------- | ----------------------- |
| Overall CPU usage   | Below 60%   | 60–85%          | Above 85%               |
| Available RAM       | Above 30%   | 15–30%          | Below 10%               |
| I/O wait            | Below 10%   | 10–25%          | Above 25%               |
| Swap activity       | None        | Occasional      | Continuous              |
| DHCP responsiveness | Normal      | Slight delays   | Service degradation     |

**My recommendation:** Keep running rclone with `--transfers 2` and `--checkers 2` for now. Nothing in the process output alone suggests that you need to stop it.

Since you are copying between CIFS and CephFS through the DHCP server, I would be more concerned about sustained memory pressure, network saturation and I/O wait than the 112% process CPU usage.

Run the following and share the output for a more accurate assessment:

```
free -h
uptime
vmstat 5 6
```

The current process statistics alone are insufficient to determine whether rclone is negatively affecting the DHCP server's other services.No, those numbers are **not necessarily bad**, but I would monitor the memory usage and overall server load, particularly because this is a DHCP server performing other duties.

## **1. Breakdown of the current resource usage**

| Metric       | Current value         | Assessment                    |
| ------------ | --------------------- | ----------------------------- |
| PID          | 3867982               | Process identifier            |
| CPU          | 112%                  | Reasonable on a 4-core server |
| Memory       | 16.2%                 | Worth monitoring              |
| RSS          | 283,492 KiB (277 MiB) | Moderate memory consumption   |
| Elapsed time | 8 min 23 sec          | Normal                        |
| Transfers    | 2                     | Conservative                  |
| Checkers     | 2                     | Conservative                  |

## **2. Is 112% CPU usage bad?**

Linux measures process CPU usage relative to a single logical CPU. Therefore, a process can exceed 100% when it uses multiple CPUs.

Since your DHCP server has four logical CPUs, its theoretical maximum is 400%.

Rclone's share of total CPU capacity

# **28%**

0%

100% (all 4 CPUs)

Rclone CPU consumption

**112%**

Total server CPU capacity

**400%**

Remaining capacity before other processes

**288%**

Also, if this output came from `ps`, the CPU percentage represents average CPU usage over the process's lifetime, rather than instantaneous usage.

## **3. Is 16.2% memory usage bad?**

Rclone is currently using approximately 277 MiB of resident physical memory.

This is not particularly high for rclone, but it is worth monitoring on a server with limited RAM.

The more important metric is how much memory remains available across the entire server.

Run:

```
free -h
```

Pay particular attention to the `available` column and swap usage.

## **4. Check the overall server health**

I recommend running:

```
vmstat 5
```

This displays server resource usage every five seconds.

| Column | Meaning                   | Potential concern          |
| ------ | ------------------------- | -------------------------- |
| `r`    | Processes waiting for CPU | Consistently above 4       |
| `b`    | Processes blocked on I/O  | Persistently elevated      |
| `si`   | Memory swapped in         | Sustained nonzero activity |
| `so`   | Memory swapped out        | Sustained nonzero activity |
| `us`   | User CPU usage            | Consistently high          |
| `sy`   | Kernel CPU usage          | Consistently high          |
| `id`   | Idle CPU percentage       | Consistently near 0%       |
| `wa`   | CPU waiting for I/O       | Sustained high values      |

Ignore the first row of `vmstat`, as it represents averages since system boot.

## **5. Monitor the rclone process specifically**

```
top -p 3867982
```

Or:

```
watch -n 5 'ps -p 3867982 -o pid,%cpu,%mem,rss,etime'
```

## **6. When should you be concerned?**

These are approximate monitoring guidelines, not hard limits.

| Metric              | Comfortable | Monitor closely | Concerning if sustained |
| ------------------- | ----------- | --------------- | ----------------------- |
| Overall CPU usage   | Below 60%   | 60–85%          | Above 85%               |
| Available RAM       | Above 30%   | 15–30%          | Below 10%               |
| I/O wait            | Below 10%   | 10–25%          | Above 25%               |
| Swap activity       | None        | Occasional      | Continuous              |
| DHCP responsiveness | Normal      | Slight delays   | Service degradation     |

**My recommendation:** Keep running rclone with `--transfers 2` and `--checkers 2` for now. Nothing in the process output alone suggests that you need to stop it.

Since you are copying between CIFS and CephFS through the DHCP server, I would be more concerned about sustained memory pressure, network saturation and I/O wait than the 112% process CPU usage.

Run the following and share the output for a more accurate assessment:

```
free -h
uptime
vmstat 5 6
```

The current process statistics alone are insufficient to determine whether rclone is negatively affecting the DHCP server's other services.
| Available RAM | Above 800 MiB | 500–800 MiB | Below 500 MiB |
| Overall CPU utilization | Below 50% | 50–80% | Sustained above 80% |
| I/O wait (`wa`) | Below 10% | 10–25% | Sustained above 25% |
| Swap activity (`si`/`so`) | Zero | Occasional | Sustained |
| DHCP service performance | Normal | Degraded | Disrupted |

These are conservative, approximate thresholds for this DHCP host, not hard
limits. As general reference points, overall CPU below 60% and available RAM
above 30% are comfortable; monitor more closely at 60–85% CPU or 15–30%
available RAM, and investigate sustained CPU above 85% or available RAM below
10%. Sustained resource pressure, network saturation, I/O wait, or DHCP
degradation matters more than a single rclone process reading. Keep monitoring
the server while rclone runs; process statistics alone cannot establish whether
other services are affected.
