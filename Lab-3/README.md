# Lab 3: Round Robin CPU Scheduling Algorithm

## Experiment Information
- **Experiment No:** 03
- **Experiment Name:** Analysis of Round Robin CPU Scheduling Algorithm
- **Submission Date:** November 16, 2025

## Theory

Round Robin is a preemptive CPU scheduling algorithm that ensures all ready processes get a fair chance to use the CPU. Each process is given a fixed time slice called a **time quantum**. If a process does not complete within this time, it is paused and placed at the end of the ready queue, allowing the next process to run.

### Key Characteristics

1. **Preemptive Nature:**
   - No single process can monopolize the CPU
   - Shorter tasks finish quickly
   - Longer tasks make steady progress through multiple turns
   - Improves system responsiveness

2. **Time Quantum Selection:**
   - **Too Small:** Causes frequent context switches, reducing efficiency
   - **Too Large:** System behaves like FCFS, limiting preemption benefits
   - **Optimal:** Balances fairness with overhead, ensuring smooth CPU utilization

### Performance Metrics

- **Turnaround Time (TAT):** Total time from arrival to completion
- **Waiting Time (WT):** Time spent waiting in ready queue
- **Response Time:** Time from arrival to first execution

---

## Problem 1: Round Robin without Arrival Time

### Objective
Compute average waiting time and average turnaround time for Round Robin Scheduling (without arrival time).

### Code

```python
import pandas as pd

n = int(input("Enter the number of processes: "))
tq = int(input("Enter the time quantum: "))

burst_time = []
for i in range(n):
    bt = int(input(f"Enter burst time for Process {i+1}: "))
    burst_time.append(bt)

remaining_time = burst_time.copy()
completion_time = [0] * n
waiting_time = [0] * n
turnaround_time = [0] * n

current_time = 0
completed = 0

while completed < n:
    for i in range(n):
        if remaining_time[i] > 0:
            if remaining_time[i] > tq:
                current_time += tq
                remaining_time[i] -= tq
            else:
                current_time += remaining_time[i]
                remaining_time[i] = 0
                completion_time[i] = current_time
                completed += 1

for i in range(n):
    turnaround_time[i] = completion_time[i]
    waiting_time[i] = turnaround_time[i] - burst_time[i]

df = pd.DataFrame({
    "Process": [i+1 for i in range(n)],
    "Burst Time": burst_time,
    "Completion Time": completion_time,
    "Waiting Time": waiting_time,
    "Turnaround Time": turnaround_time
})

print(df.to_string(index=False))
print(f"\nAverage Waiting Time: {sum(waiting_time)/n:.2f}")
print(f"Average Turnaround Time: {sum(turnaround_time)/n:.2f}")
```

### Output

![Round Robin without Arrival Time](screenshots/p1.png)

### Discussion

This implementation runs processes in cyclic order using a uniform time quantum:
- All processes are assumed to arrive at time 0
- CPU continuously rotates among all active processes
- Ensures fairness in execution and equal processor access
- Simple implementation without considering arrival dynamics
- Good for time-sharing systems with equal priority processes

---

## Problem 2: Round Robin with Arrival Time

### Objective
Compute average waiting time and average turnaround time for Round Robin Scheduling (with arrival time).

### Code

```python
import pandas as pd
import numpy as np

n = int(input("Enter the number of processes: "))
tq = int(input("Enter the time quantum: "))

arrival_time = []
burst_time = []

for i in range(n):
    at = int(input(f"Enter arrival time for Process {i+1}: "))
    bt = int(input(f"Enter burst time for Process {i+1}: "))
    arrival_time.append(at)
    burst_time.append(bt)

remaining_time = burst_time.copy()
completion_time = [0] * n
waiting_time = [0] * n
turnaround_time = [0] * n

current_time = 0
completed = 0

while completed < n:
    executed = False
    for i in range(n):
        if arrival_time[i] <= current_time and remaining_time[i] > 0:
            executed = True
            if remaining_time[i] > tq:
                current_time += tq
                remaining_time[i] -= tq
            else:
                current_time += remaining_time[i]
                remaining_time[i] = 0
                completion_time[i] = current_time
                completed += 1
    if not executed:
        current_time += 1

for i in range(n):
    turnaround_time[i] = completion_time[i] - arrival_time[i]
    waiting_time[i] = turnaround_time[i] - burst_time[i]

df = pd.DataFrame({
    "Process": [i+1 for i in range(n)],
    "Arrival Time": arrival_time,
    "Burst Time": burst_time,
    "Completion Time": completion_time,
    "Waiting Time": waiting_time,
    "Turnaround Time": turnaround_time
})

print(df.to_string(index=False))
print(f"\nAverage Waiting Time: {np.mean(waiting_time):.2f}")
print(f"Average Turnaround Time: {np.mean(turnaround_time):.2f}")
```

### Output

![Round Robin with Arrival Time](screenshots/p2.png)

### Discussion

This program considers process arrival times:
- Processes are executed according to their arrival order
- CPU remains idle until the next process arrives if none are ready
- Models realistic scheduling where tasks don't all begin simultaneously
- Better represents actual operating system behavior
- Accounts for dynamic process entry into the system

---

## Problem 3: Round Robin with Arrival Time and Context Switch Overhead

### Objective
Compute average waiting time and turnaround time for Round Robin Scheduling with arrival time, considering context switch overhead.

### Code

```python
import pandas as pd
import numpy as np

n = int(input("Enter the number of processes: "))
tq = int(input("Enter the time quantum: "))
overhead = int(input("Enter context switch overhead: "))

arrival_time = []
burst_time = []

for i in range(n):
    at = int(input(f"Enter arrival time for Process {i+1}: "))
    bt = int(input(f"Enter burst time for Process {i+1}: "))
    arrival_time.append(at)
    burst_time.append(bt)

remaining_time = burst_time.copy()
completion_time = [0] * n
waiting_time = [0] * n
turnaround_time = [0] * n

current_time = 0
completed = 0
last_pid = -1

while completed < n:
    executed = False
    for i in range(n):
        if arrival_time[i] <= current_time and remaining_time[i] > 0:
            executed = True
            
            # Add context switch overhead when switching to a different process
            if last_pid != i and last_pid != -1:
                current_time += overhead
            
            last_pid = i
            
            if remaining_time[i] > tq:
                current_time += tq
                remaining_time[i] -= tq
            else:
                current_time += remaining_time[i]
                remaining_time[i] = 0
                completion_time[i] = current_time
                completed += 1
            break  # Process one at a time in round-robin fashion
            
    if not executed:
        current_time += 1

for i in range(n):
    turnaround_time[i] = completion_time[i] - arrival_time[i]
    waiting_time[i] = turnaround_time[i] - burst_time[i]

df = pd.DataFrame({
    "Process": [i+1 for i in range(n)],
    "Arrival Time": arrival_time,
    "Burst Time": burst_time,
    "Completion Time": completion_time,
    "Waiting Time": waiting_time,
    "Turnaround Time": turnaround_time
})

print("\n" + df.to_string(index=False))
print(f"\nAverage Waiting Time: {np.mean(waiting_time):.2f}")
print(f"Average Turnaround Time: {np.mean(turnaround_time):.2f}")
print(f"Total Context Switch Overhead Incurred: {overhead * (sum(1 for _ in range(n)) - 1)} (approximate)")
```

### Output

![Round Robin with Context Switch Overhead](screenshots/p3.png)

### Discussion

This version includes context switch overhead:
- Adds overhead time when CPU switches between processes
- Reflects realistic system delays from context switching
- Shows impact of switching overhead on total execution time
- Maintains fair time allocation despite increased overhead
- Demonstrates trade-off between fairness and efficiency
- Important for understanding real-world scheduling costs

---

## Comparison of Three Implementations

| Feature | Without Arrival | With Arrival | With Overhead |
|---------|----------------|--------------|---------------|
| Arrival Time | All at t=0 | Variable | Variable |
| CPU Idle Time | No | Yes | Yes |
| Context Switch Cost | Not considered | Not considered | Included |
| Realism | Low | Medium | High |
| Complexity | Simple | Moderate | Complex |

## Performance Analysis

### Advantages of Round Robin
- **Fairness:** All processes get equal CPU time
- **No Starvation:** Every process eventually executes
- **Good Response Time:** Especially with small time quantum
- **Predictable:** Performance is consistent across all processes

### Disadvantages
- **Context Switch Overhead:** Frequent switching reduces efficiency
- **Average Waiting Time:** May be higher than SJF for batch jobs
- **Quantum Selection:** Difficult to choose optimal value
- **Performance Degradation:** With too many processes

## Conclusion

The Round Robin scheduling algorithm provides:

1. **Balanced CPU Access:** Through cyclic time slice allocation
2. **Dynamic Handling:** Considers varying arrival times and idle periods
3. **Realistic Modeling:** Includes context switch overhead
4. **Fair Scheduling:** Predictable waiting and turnaround times

**Key Findings:**
- Time quantum choice critically affects performance
- Context switches add measurable overhead
- Well-suited for interactive and time-sharing systems
- Provides good responsiveness with appropriate quantum

Overall, Round Robin emphasizes fairness and responsiveness over minimal average waiting time, making it ideal for multi-user systems where all processes should receive regular CPU attention.

---

## References
- Operating System Concepts by Silberschatz, Galvin, and Gagne
- RUET Operating Systems Lab Manual
