# Lab 1: CPU Scheduling - FCFS Algorithm

## Experiment Information
- **Experiment No:** 01
- **Experiment Name:** Process Scheduling with Arrival & Idle Time Considerations
- **Submission Date:** September 21, 2024

## Theory

CPU scheduling is the method an operating system uses to decide which process will run on the CPU when multiple processes are waiting. It ensures efficiency, fairness, and better use of system resources. For this lab, we implemented the concept of First Come First Serve (FCFS) scheduling algorithm.

### Key Terms

- **Arrival Time (AT):** The time a process arrives or enters the ready queue.
- **Burst Time (BT):** The total CPU time required by a process to complete.
- **Completion Time (CT):** The time when a process finishes execution.
- **Turnaround Time (TAT):** Total time a process spends in the system.
  ```
  TAT = CT - AT
  ```
- **Waiting Time (WT):** Time a process spends waiting in the queue.
  ```
  WT = TAT - BT
  ```

### Approach

1. **First Program (FCFS without Arrival Time):**
   - Assumes all processes are ready at time 0
   - Processes are executed one after another in the order they arrive
   - Simple but less realistic scenario

2. **Second Program (FCFS with Arrival Time and Idle Time):**
   - Processes may arrive at different times
   - CPU stays idle until the next process arrives if no process is available
   - More realistic model of actual system behavior

---

## Problem 1: Process Scheduling without Arrival Time

### Objective
Implement FCFS scheduling assuming all processes arrive at time 0.

### Code

```python
import pandas as pd
import numpy as np

def schedule():
    n = int(input("Enter number of processes: "))
    burst_time = []
    for i in range(n):
        bt = int(input(f"Enter burst time for process {i+1}: "))
        burst_time.append(bt)

    waiting_time = [0] * n
    turnaround_time = [0] * n

    for i in range(1, n):
        waiting_time[i] = waiting_time[i-1] + burst_time[i-1]

    for i in range(n):
        turnaround_time[i] = waiting_time[i] + burst_time[i]

    data = {
        "Process": [f"P{i+1}" for i in range(n)],
        "Burst Time": burst_time,
        "Waiting Time": waiting_time,
        "Turnaround Time": turnaround_time
    }
    df = pd.DataFrame(data)
    print("\nResult Table:")
    print(df.to_string(index=False))
    avg_waiting = np.mean(waiting_time)
    avg_turnaround = np.mean(turnaround_time)

    print(f"\nAverage Waiting Time: {avg_waiting:.2f}")
    print(f"Average Turnaround Time: {avg_turnaround:.2f}")

if __name__ == "__main__":
    schedule()
```

### Output

![Output 1](screenshots/Output-1.png)

---

## Problem 2: Process Scheduling with Arrival Time

### Objective
Implement FCFS scheduling considering process arrival times and CPU idle time.

### Code

```python
import pandas as pd
import numpy as np

def schedule():
    n = int(input("Enter number of processes: "))
    processes = []
    
    for i in range(n):
        at = int(input(f"Enter arrival time for process {i+1}: "))
        bt = int(input(f"Enter burst time for process {i+1}: "))
        processes.append([f"P{i+1}", at, bt])

    processes.sort(key=lambda x: x[1])

    waiting_time = [0]*n
    turnaround_time = [0]*n
    start_time = [0] * n
    completion_time = [0]*n

    current_time = 0

    for i in range(n):
        name, at, bt = processes[i]

        if current_time < at:
            current_time = at

        start_time[i] = current_time
        waiting_time[i] = start_time[i] - at
        turnaround_time[i] = waiting_time[i] + bt
        completion_time[i] = start_time[i] + bt

        current_time += bt

    data = {
        "Process": [p[0] for p in processes],
        "Arrival Time": [p[1] for p in processes],
        "Burst Time": [p[2] for p in processes],
        "Start Time": start_time,
        "Completion Time": completion_time,
        "Waiting Time": waiting_time,
        "Turnaround Time": turnaround_time,
    }
    df = pd.DataFrame(data)
    print("\nResult Table:")
    print(df.to_string(index=False))

    avg_waiting = np.mean(waiting_time)
    avg_turnaround = np.mean(turnaround_time)

    print(f"\nAverage Waiting Time: {avg_waiting:.2f}")
    print(f"Average Turnaround Time: {avg_turnaround:.2f}")

if __name__ == "__main__":
    schedule()
```

### Output

![Output 2](screenshots/Output-2.png)

---

## Discussion

In this lab, we implemented two Python programs for the FCFS (First Come First Serve) scheduling algorithm:

1. **First Program:** We worked on the simpler case where all processes are assumed to be present in the ready queue from the beginning. This allowed us to schedule them in order without considering arrival time differences.

2. **Second Program:** We introduced a more practical scenario by considering different arrival times for each process. We incorporated a sorting method to arrange processes based on their arrival time before scheduling. This provides a better reflection of how real operating systems manage processes.

Since the second program already accounted for both arrival times and CPU idle periods, it effectively covered all the conditions we intended to test, making it a more complete and realistic approach compared to the first.

## Conclusion

We successfully implemented the FCFS scheduling algorithm with and without arrival time considerations. The programs calculate:
- Completion Time
- Turnaround Time  
- Waiting Time
- Average Turnaround Time
- Average Waiting Time

These performance metrics provide a clear understanding of how efficiently CPU scheduling is handled under the FCFS algorithm. The implementation confirms that FCFS is a straightforward scheduling approach where processes are executed in the order they arrive, though it may not be optimal for minimizing average waiting time when process burst times vary significantly.

---

## References
- Operating System Concepts by Silberschatz, Galvin, and Gagne
- RUET Operating Systems Lab Manual
