# Lab 2: Shortest Job First (SJF) CPU Scheduling Algorithm

## Experiment Information
- **Experiment No:** 02
- **Experiment Name:** Analysis of Shortest Job First (SJF) CPU Scheduling Algorithm
- **Submission Date:** November 16, 2025

## Theory

Shortest Job First (SJF) is a CPU scheduling algorithm where the process with the smallest burst time among the arrived processes is selected for execution. This algorithm aims to minimize the average waiting time for processes.

### Types of SJF

1. **Non-Preemptive SJF:**
   - Once a process starts execution, it runs to completion without interruption
   - Process selection is based on shortest burst time among arrived processes

2. **Preemptive SJF (Shortest Remaining Time First - SRTF):**
   - A newly arrived process with a smaller remaining burst time can preempt the currently running process
   - CPU always executes the process with shortest remaining time

### Key Formulas

**Turnaround Time (TAT):**
```
TAT = CT - AT
```
where CT = Completion Time, AT = Arrival Time

**Waiting Time (WT):**
```
WT = TAT - BT
```
where BT = Burst Time

### Features

- Considers arrival time of processes
- CPU may be idle initially or between processes
- Efficiently jumps to the next available process
- Minimizes average waiting time compared to FCFS

---

## Problem 1: Non-Preemptive SJF with Arrival Time

### Objective
Compute average waiting time and turnaround time for SJF scheduling with arrival time (non-preemptive).

### Code

```python
import pandas as pd

n = int(input("Enter the number of processes: "))
arrival_time = []
burst_time = []

for i in range(n):
    at = int(input(f"Enter the arrival time for process {i}: "))
    bt = int(input(f"Enter the burst time for process {i}: "))
    arrival_time.append(at)
    burst_time.append(bt)

completed = [False] * n
completion_time = [0] * n
waiting_time = [0] * n
turnaround_time = [0] * n
time = 0
completed_count = 0

while completed_count < n:
    idx = -1
    min_bt = float('inf')

    for i in range(n):
        if not completed[i] and arrival_time[i] <= time:
            if burst_time[i] < min_bt:
                min_bt = burst_time[i]
                idx = i
            elif burst_time[i] == min_bt:
                if arrival_time[i] < arrival_time[idx]:
                    idx = i
                elif arrival_time[i] == arrival_time[idx] and i < idx:
                    idx = i

    if idx == -1:
        time = min(arrival_time[i] for i in range(n) if not completed[i])
        continue

    time += burst_time[idx]
    completion_time[idx] = time
    turnaround_time[idx] = completion_time[idx] - arrival_time[idx]
    waiting_time[idx] = turnaround_time[idx] - burst_time[idx]
    completed[idx] = True
    completed_count += 1

df = pd.DataFrame({
    "Process": [i for i in range(n)],
    "Arrival Time": arrival_time,
    "Burst Time": burst_time,
    "Waiting Time": waiting_time,
    "Turnaround Time": turnaround_time
})

print(df.to_string(index=False))
print(f"\nAverage Waiting Time: {sum(waiting_time)/n:g}")
print(f"Average Turnaround Time: {sum(turnaround_time)/n:g}")
```

### Output

![Non-Preemptive SJF Output](screenshots/p1.png)

### Discussion

In non-preemptive SJF, the CPU selects the next process based on the shortest burst time among those that have arrived. This approach:
- Reduces overall waiting time compared to FCFS
- Waiting times depend on both burst and arrival times
- Turnaround times reflect total system time for each process
- Prioritizes shorter processes without interruption
- May lead to starvation for longer processes

---

## Problem 2: Preemptive SJF (SRTF) with Arrival Time

### Objective
Compute average waiting time and turnaround time for SJF scheduling with arrival time (preemptive).

### Code

```python
import pandas as pd

n = int(input("Enter the number of processes: "))
arrival_time = []
burst_time = []

for i in range(n):
    at = int(input(f"Enter the arrival time for process {i}: "))
    bt = int(input(f"Enter the burst time for process {i}: "))
    arrival_time.append(at)
    burst_time.append(bt)

remaining_time = burst_time[:]
completion_time = [0] * n
turnaround_time = [0] * n
waiting_time = [0] * n
done = [False] * n

time = min(arrival_time)
completed = 0

while completed < n:
    idx = -1
    min_remaining = float('inf')

    for i in range(n):
        if not done[i] and arrival_time[i] <= time and remaining_time[i] > 0:
            if remaining_time[i] < min_remaining:
                min_remaining = remaining_time[i]
                idx = i
            elif remaining_time[i] == min_remaining:
                if arrival_time[i] < arrival_time[idx] or (arrival_time[i] == arrival_time[idx] and i < idx):
                    idx = i

    if idx == -1:
        next_at = min(arrival_time[i] for i in range(n) if not done[i])
        time = next_at
        continue

    remaining_time[idx] -= 1
    time += 1

    if remaining_time[idx] == 0:
        done[idx] = True
        completed += 1
        completion_time[idx] = time
        turnaround_time[idx] = completion_time[idx] - arrival_time[idx]
        waiting_time[idx] = turnaround_time[idx] - burst_time[idx]

df = pd.DataFrame({
    "Process": [i for i in range(n)],
    "Arrival Time": arrival_time,
    "Burst Time": burst_time,
    "Waiting Time": waiting_time,
    "Turnaround Time": turnaround_time
})

print(df.to_string(index=False))
print(f"\nAverage Waiting Time: {sum(waiting_time)/n:g}")
print(f"Average Turnaround Time: {sum(turnaround_time)/n:g}")
```

### Output

![Preemptive SJF Output](screenshots/p2.png)

### Discussion

In preemptive SJF (SRTF), the CPU always picks the process with the shortest remaining burst time:
- Allows dynamic process switching based on remaining time
- Further reduces average waiting and turnaround times
- Handles idle periods by jumping to next arrival
- More responsive to short processes arriving later
- Requires more context switches than non-preemptive version
- Better overall performance but higher overhead

---

## Comparison: Non-Preemptive vs Preemptive SJF

| Aspect | Non-Preemptive SJF | Preemptive SJF (SRTF) |
|--------|-------------------|----------------------|
| Process Switching | Only at completion | Any time a shorter job arrives |
| Average WT | Lower than FCFS | Lowest among all algorithms |
| Context Switches | Fewer | More frequent |
| Starvation Risk | High for long jobs | Very high for long jobs |
| Implementation | Simpler | More complex |

## Conclusion

This experiment demonstrates the Shortest Job First (SJF) CPU scheduling algorithm in both non-preemptive and preemptive modes:

1. **Non-Preemptive SJF:** Each process runs to completion in order of burst time, significantly reducing waiting and turnaround times compared to FCFS.

2. **Preemptive SJF:** The CPU always selects the process with shortest remaining time, further optimizing performance metrics.

Both implementations consider:
- Process arrival times
- CPU idle periods when no process is ready
- Efficient resource utilization

**Key Findings:**
- SJF minimizes average waiting time theoretically
- Preemptive SJF provides better response time for short processes
- Both approaches risk starvation for longer processes
- Arrival time consideration makes simulations more realistic

Overall, SJF demonstrates excellent CPU utilization and process scheduling efficiency, especially beneficial for batch systems with predictable job lengths.

---

## References
- Operating System Concepts by Silberschatz, Galvin, and Gagne
- RUET Operating Systems Lab Manual
