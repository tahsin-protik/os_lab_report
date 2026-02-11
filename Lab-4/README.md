# Lab 4: Banker's Algorithm - Deadlock Avoidance

## Experiment Information
- **Experiment No:** 04
- **Experiment Name:** Implementation of Banker's Safety Algorithm and Resource Request Algorithm
- **Submission Date:** November 23, 2025

## Theory

The Banker's Algorithm is a classic deadlock-avoidance technique used in operating systems to ensure that resource allocation always keeps the system in a **safe state**. A safe state is one where the system can allocate resources to every process in some order and still avoid deadlock.

### Components of Banker's Algorithm

#### 1. Safety Algorithm

The Safety Algorithm evaluates whether the system can allocate resources to every process in some valid order without leading to deadlock. 

**Working Principle:**
- Checks if currently available resources can satisfy the remaining needs of at least one process
- If yes, assumes that process will finish and release its resources
- Simulation continues until all processes can theoretically complete
- If such a sequence exists, the system is **safe**; otherwise, it is **unsafe**

#### 2. Resource Request Algorithm

The Resource Request Algorithm is used when a process asks for additional resources.

**Working Principle:**
- Verifies the request does not exceed the process's declared maximum need
- Checks if the resources are currently available
- Tentatively allocates the resources
- Runs the Safety Algorithm to ensure the new state is safe
- If safe, approves the request; otherwise, rolls back and denies the request

### Key Data Structures

- **Available:** Vector indicating available instances of each resource type
- **Max:** Matrix declaring maximum demand of each process
- **Allocation:** Matrix showing currently allocated resources to each process
- **Need:** Matrix representing remaining resource needs
  ```
  Need[i][j] = Max[i][j] - Allocation[i][j]
  ```

### Safety Check Algorithm

```
1. Initialize Work = Available and Finish[i] = false for all i
2. Find an index i such that:
   - Finish[i] = false
   - Need[i] <= Work
3. If found:
   - Work = Work + Allocation[i]
   - Finish[i] = true
   - Go to step 2
4. If all Finish[i] = true, system is in safe state
```

---

## Problem 1: Banker's Safety Algorithm

### Objective
Determine if the system is in a safe state and print the safe sequence if it exists.

### Code

```python
import pandas as pd
import numpy as np

n = int(input('Enter the number of processes: '))
m = int(input('Enter the number of resource types: '))

print('\nEnter max matrix values: ')
maximum = []
for i in range(n):
    row = list(map(int, input(f"Max for P{i}: ").split()))
    maximum.append(row)

print('\nEnter allocation matrix values: ')
allocation = []
for i in range(n):
    row = list(map(int, input(f"Allocation for P{i}: ").split()))
    allocation.append(row)

print("\nEnter AVAILABLE resources: ")
available = list(map(int, input().split()))

maximum = np.array(maximum)
allocation = np.array(allocation)
available = np.array(available)

need = maximum - allocation
df = pd.DataFrame({
    "Process": [f"P{i}" for i in range(n)],
    "Max": maximum.tolist(),
    "Allocation": allocation.tolist(),
    "Need": need.tolist()
})
print(df)

# Banker's Algorithm
finish = [False] * n
safe_sequence = []
work = available.copy()

while len(safe_sequence) < n:
    allocated_in_this_round = False

    for i in range(n):
        if not finish[i] and all(need[i] <= work):
            work = work + allocation[i]
            finish[i] = True
            safe_sequence.append(f"P{i}")
            allocated_in_this_round = True

    if not allocated_in_this_round:
        break

print("\n===== SYSTEM STATUS =====")
if len(safe_sequence) == n:
    print("The system is in a SAFE state.")
    print("Safe Sequence:", " → ".join(safe_sequence))
else:
    print("The system is NOT in a safe state.")
```

### Output

![Safety Algorithm - Example 1](screenshots/safety.png)

![Safety Algorithm - Example 2](screenshots/safety2.png)

![Safety Algorithm - Example 3](screenshots/safety3.png)

### Discussion

The Safety Algorithm determines whether the system is in a safe state:

**Key Features:**
- Checks if available resources can satisfy at least one process's remaining needs
- Simulates process completion and resource release
- Iterates until all processes are validated or no progress can be made
- Produces a safe sequence if the system is safe

**Advantages:**
- Prevents deadlock before it occurs
- Provides clear indication of system state
- Shows possible execution order for safe completion

**Limitations:**
- Requires advance knowledge of maximum resource needs
- Conservative approach may underutilize resources
- Overhead of checking every allocation request

---

## Problem 2: Resource Request Algorithm

### Objective
Implement the Resource Request Algorithm to handle dynamic resource allocation requests while maintaining system safety.

### Code

```python
import numpy as np
import pandas as pd

n = int(input("Enter number of processes: "))
m = int(input("Enter number of resource types: "))

print("\nEnter MAX matrix:")
max_matrix = []
for i in range(n):
    max_matrix.append(list(map(int, input(f"Max for P{i}: ").split())))

print("\nEnter ALLOCATION matrix:")
alloc_matrix = []
for i in range(n):
    alloc_matrix.append(list(map(int, input(f"Allocation for P{i}: ").split())))

available = np.array(list(map(int, input("\nEnter AVAILABLE resources: ").split())))

max_matrix = np.array(max_matrix)
alloc_matrix = np.array(alloc_matrix)
need_matrix = max_matrix - alloc_matrix

df = pd.DataFrame({
    "Process": [f"P{i}" for i in range(n)],
    "Max": max_matrix.tolist(),
    "Allocation": alloc_matrix.tolist(),
    "Need": need_matrix.tolist()
})

print("\n===== INITIAL RESOURCE TABLE =====")
print(df.to_string(index=False))

p = int(input("\nEnter process number making the request: "))
request = np.array(list(map(int, input("Enter request vector: ").split())))

if any(request > need_matrix[p]):
    print("\nProcess exceeded maximum claim.")
    exit()

if any(request > available):
    print("\nResources not available. Process must wait.")
    exit()

available_temp = available - request
alloc_temp = alloc_matrix.copy()
alloc_temp[p] = alloc_temp[p] + request
need_temp = max_matrix - alloc_temp

finish = [False] * n
safe_sequence = []
work = available_temp.copy()

while len(safe_sequence) < n:
    progress = False
    for i in range(n):
        if not finish[i] and all(need_temp[i] <= work):
            work = work + alloc_temp[i]
            finish[i] = True
            safe_sequence.append(f"P{i}")
            progress = True
    if not progress:
        break

print("\n===== RESULT =====")

if len(safe_sequence) == n:
    print("Request can be granted.")
    print("System remains safe.")
    print("Safe Sequence:", " → ".join(safe_sequence))
    available = available_temp
    alloc_matrix = alloc_temp
    need_matrix = need_temp
else:
    print("Request cannot be granted. System becomes unsafe.")
    exit()

df_final = pd.DataFrame({
    "Process": [f"P{i}" for i in range(n)],
    "Max": max_matrix.tolist(),
    "Allocation": alloc_matrix.tolist(),
    "Need": need_matrix.tolist()
})

print("\n===== UPDATED RESOURCE TABLE =====")
print(df_final.to_string(index=False))

print("\nRequest granted successfully.")
```

### Output

![Resource Request Algorithm](screenshots/resource%20request.png)

### Discussion

The Resource Request Algorithm ensures safe resource allocation:

**Request Validation Steps:**
1. **Check Maximum Claim:** Request must not exceed declared maximum need
2. **Check Availability:** Requested resources must be currently available
3. **Tentative Allocation:** Temporarily allocate resources to the requesting process
4. **Safety Check:** Run Safety Algorithm on the new state
5. **Decision:** Grant if safe, deny and rollback if unsafe

**Key Features:**
- Prevents deadlock by checking safety before commitment
- Handles dynamic resource requests at runtime
- Maintains system in safe state at all times
- Provides clear feedback on request approval/denial

**Advantages:**
- Guarantees deadlock-free operation
- Dynamic resource management
- Predictable system behavior

**Limitations:**
- Processes must declare maximum needs in advance
- May reject valid requests to maintain safety
- Computational overhead for safety checks

---

## Comparison: Safety vs Resource Request Algorithm

| Aspect | Safety Algorithm | Resource Request Algorithm |
|--------|-----------------|---------------------------|
| Purpose | Check if system is safe | Handle resource requests |
| When Used | System state verification | Before granting resources |
| Input | Current system state | Request + current state |
| Output | Safe/unsafe + sequence | Grant/deny decision |
| Frequency | As needed | Every resource request |

## Practical Considerations

### When to Use Banker's Algorithm
- Systems with known maximum resource requirements
- Critical systems where deadlock must be avoided
- Banking and financial transaction systems
- Real-time systems with strict timing requirements

### Limitations in Real Systems
- **Maximum Need Requirement:** Processes must know and declare maximum needs
- **Fixed Resources:** Number of resources must be constant
- **Process Independence:** Assumes processes don't share resources outside the algorithm
- **Performance Overhead:** Safety checks on every request can be expensive

## Conclusion

This experiment demonstrates the Banker's Algorithm for deadlock avoidance:

1. **Safety Algorithm:** Determines if the system is in a safe state and identifies a safe execution sequence.

2. **Resource Request Algorithm:** Handles dynamic resource allocation while maintaining system safety through tentative allocation and safety verification.

**Key Learnings:**
- Deadlock avoidance is possible with proper resource management
- Safety comes at the cost of resource utilization
- Advance knowledge of maximum needs is essential
- The algorithm provides strong guarantees for deadlock-free operation

**Real-World Applications:**
- Database transaction management
- Operating system resource allocation
- Cloud computing resource scheduling
- Industrial control systems

The Banker's Algorithm remains a fundamental technique in operating systems, providing theoretical foundation for understanding deadlock avoidance, though modern systems often use simpler heuristics due to its practical limitations.

---

## References
- Operating System Concepts by Silberschatz, Galvin, and Gagne
- RUET Operating Systems Lab Manual
- Dijkstra, E. W. (1965). "Cooperating Sequential Processes"
