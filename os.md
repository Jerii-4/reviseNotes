An operating system is a system software that manages computer hardware and software and provide services to programs. It acts as a **middle layer** between user and hardware. without OS you have to manually control cpu, no multitasking, no file system and process isolation.

main goals of OS are
 1. Resource Utilization like cpu, memory etc...
 2. Convenience- user dont have to worry about hardware complexity.
 3. Fairness - Multiple processes share CPU fairly
 4. Protection - Prevents one process from accessing other process's memory

Types of OS

1. Batch OS - Executes Jobs in Batches, user submits jobs and it is processed one by one. Used for repetitive tasks.
2. Multiprogramming OS - Multiple programs are loaded into memory simultaneously, if a process waits for a resource cpu switches to another process. Context switching - process of saving the current state to a pcb and load previously saved state. PCB is a DS that is used to store info about the process. it will have process id, state, program counter, registers, memory management info, I/O status info.
3. Multitasking OS - Mutliple tasks are loaded to the CPU and are asked to run simultanouesly.
4. time sharing OS - Each process or user has limited time slice. After the time slice, the CPU switches the process.
5. Real Time OS - This OS should guarantee response within stricter time limits. Soft RTOS and Hard RTOS.
6. Distributed OS - manages computer that are connected via same network. appear as a single system to user.
   
 Process 
 it is a program in execution. its not just code, it also has program counters, stack, heap, data segment, registers and files.
 
 process VS program
 
  program is a passive entity that is stored in the disk and that program when in execution is known as the process. for eg: when u open chrome. the chrome.exe is the program and running the chrome is the process.
  
  Process states
  1. New - a new process is created
  2. ready - the process is ready to be executed
  3. running - The process is being executed on the cpu
  4. waiting - Process waiting for I/O
  5. Terminated - Process has terminated execution.

PCB
 Process control block is used to save the current saved state for each process. used for context switching.
 
 CPU scheduling 
 
 it  decides which preocess gets CPU.
 FCFS, SJF, Priority, and round robin
 
 throughput - based on how the cpu is being utilised. Number of processes completed within a time. the higher the better.
 
 TAT - Time from submission to completion. ie completion time - arrival time
 
 WT - Time spent in the ready queue. TAT - Burst Time
 
 Response time - From submission to first response from the process
 
 Threads
 
 smallest execution unit of a process.  it has shared memory, it is lightweight
 
 user level threads are not controlled by the kernel while kernel level threads are managed by the OS, it has thread overhead and if one process gets block entire thread gets blocked and vice versa for user level kernels.  

Multithreading is a CPU technique that allows a single process to execute multiple tasks (threads) simultaneously, sharing resources like memory to improve application responsiveness and performance.

thread scheduling is for to avoid race condition that corrupts data when 2 threads try to access same resources or data.
to avoid that there are several ways.
mutex
semaphore
spinlock
critical section

starvation is when a process never gets cpu and the cpu eventually increase the priority which is called aging to avoid starvation

IPC is when the processes share datas each other and synchronize their action since each process has different memory and other processes has no access to them.

OS creates a a memory space so that processes can access same memory. The processes maps the same memory to their adressing spaces

pipes is communication between 2 related processes. Named pipes is used for unrelated processes and it communicates as filed like object. Message passing is sharing messages between 2 process and OS acts as the intermediatery between them. Signal is sent to notify a process of an event.

sockets are endpoints of comunication of 2 processes or devices. it is mainly used for data transfer and communication. the server creates a socket, it then gets binded to a port number it listens for client connections. then it accepts then data packets are send then the connection is terminated. client create socket and connects. send/recieve then close

crtitical section is which shared memory are accessed by resources. only 1 resource at a time.

Mutual exclusion ensures Only one process enters critical section at a time. It is done using semaphores and mutex.

semaphore is used to control access to shared resources. if the value of semaphore is negative the process is asked to wait. else it proceeds as it signals. Binary semaphore has 2 values 0 or 1. if the value is 0, it means it is accessed by another resource so it waits. if it is 1 it can be accessed by other processes. same for mutex, but mutex has ownership meaning only the locked thread can unlock it.

phyisical vs logical adress.

logical adress is generated by cpu. This is the adress the program sees.and physical memory is the actual memory location in RAM. This is the memory used by hardware. OS uses memory management unit which converts logical to physical adress. So when u map the program adress to physical memory it is called adress binding. 3 types of binding -
1. compile time binding - Address fixed at compile time. If location changes → recompile.
2. Load-Time Binding - Address fixed when program is loaded.
3. execution time binding - needs MMU. Address determined during execution.
   
swapping is the process of moving a process from Ram to disk temporarily when the memory gets full and brings back when  it is needed.

paging divides logical memory into pages and physical memory into frames. It has fixed block size.
segmentation is used when the size of the block changes. it divides memory into data, code and stack. It suffers from fragmentation.

fragmentation - unused memory inside allocated block. 2 types
1. internal - contigious ununsed memory 
2. external - unnused memory but not contigious
   
Virtual memory - Running programs larger than physical RAM. Uses disk as a extension of RAM. Only required pages loaded into RAM. Demand Paging - Pages loaded into memory only when needed. Page fault - Process accesses page not currently in RAM.

Files are stored in disk as a collection of information. 
logical view of the file - file name, seen as bits, can read/write.
physcial view - stored as blocks, managed by file system.

 file operations
 Create

Create new file.

🔹 Open

Load file into memory.

🔹 Read

Read data from file.

🔹 Write

Write data to file.

🔹 Seek

Move file pointer to specific location.Close

Release file resources.

🔹 Delete

Remove file from system.

Close

Release file resources.

🔹 Delete

Remove file from system.

Single-Level Directory

All files in one directory.

Problem:

Name conflicts

No grouping

2️⃣ Two-Level Directory

Each user has separate directory.

Better organization.

3️⃣ Tree-Structured Directory

Most common.

Hierarchical:
/
  home/
      user/
  etc/
  bin/


file allocation methods
Contiguous Allocation

File stored in consecutive disk blocks.

Example:

File A → blocks 10, 11, 12, 13

Linked Allocation

Each block contains pointer to next block.

Example:

Block 10 → 25 → 7 → 19

indexed allocation

Each file has an index block.

Index block stores addresses of file blocks.

Example:

Index block:

DMA allows device to transfer data directly to RAM without CPU. Without DMA CPU must move every byte.
1️⃣ CPU configures DMA controller
2️⃣ DMA transfers data directly
3️⃣ CPU free to do other work
4️⃣ DMA interrupts when done

Buffering is Temporary storage area to smooth data transfer.
Double Buffer

One buffer being filled, other being processed.

deterministic behaviour System response time is predictable. it can be slow but predictable.

Rate Monotonic Scheduling (RMS) gives priority to smallest running tasks.
Deadline Scheduling (EDF) Task with earliest deadline gets CPU.

interupt latency is Time between interrupt occurrence and ISR start.

OS Security ensures:

Only authorized users/processes access system resources.
Confidentiality (no unauthorized access)
Integrity (no unauthorized modification)

Each process has:

Separate address space

Cannot access other process memory
it is achieved by mmu

types of access control
DAC (Discretionary Access Control)

Owner controls access.

MAC (Mandatory Access Control)

System enforces strict rules.

RBAC (Role-Based Access Control)

Access based on roles.

User Mode

Limited access

Cannot access hardware directly

Cannot modify kernel memory

Full access to hardware

Can execute privileged instructions

OS runs here

A system call is:

A request from user program to OS kernel.

Used to access:

Files

Network

Process management

Memory

Trap is:

A software interrupt used to switch to kernel mode.

system call
User Mode
   ↓
System Call
   ↓
Trap
   ↓
Kernel Mode
   ↓
Execute OS code
   ↓
Return to User Mode


impt system calls
fork() create new process. child process is the copy of the parent. 2^n
exec() replaces current program image with new program. used after fork()
open()

Opens file.

Returns file descriptor.
read()

Reads data from file descriptor.
read()

Reads data from file descriptor.

wait() waits for child process to finish executing
A zombie process in an operating system is a terminated process that still has an entry in the process table because its parent hasn't read its exit status