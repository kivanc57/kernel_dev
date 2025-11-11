


# kernel development

## mastering linux kernel development

### processes


| **Stack**   | **Heap**   |
| ----------- | ---------- |
| fast        | flexible   |
| limited     | large      |
| automatic   | manual     |
| short-lived | long-lived |

- `cat /proc/<pid>/maps | grep stack`
- `cat /proc/<pid>/maps | grep heap`

- **process** --> running instance of a program in memory
- **process instances** --> code + data + stack + heap

- process as **virtual dynamic folder** --> `cat /proc/<pid>/<proc_attr>`

---

### Virtual Address

- OS must make sure that memory allocation of every process is protected, therefore **kernel** exists.

- kernel provides a level of abstraction between process and the physical memory called **virtual address space**.

- **virtual address space** 

1. process' illusion --> each process has the whole memory address
2. bound by the architecture --> 32-bit || 64-bit
3. coordinated by kernel's memory manager + CPU's MMU

- `cat /proc/<pid>/maps`

---

### kernel and user space

- **apps run** --> CPU @ *user space*

- **kernel service** --> CPU switch to *kernel space (privileged mode)*, through APIs, syscalls, back CPU @ *user space*

---

### process descriptors

- each process is assigned with a data struct *process descriptor*

- `struct task_struct` - `<linux/sched.h>`

- `cat /proc/<pid>/status`

---

### state

0. task_running 

1. task_interruptable

2. task_uninterruptable

4. task_stopped

8. task_traced

- `cat /proc/<pid>/status | grep State`

---

### pid

- **unique process identifier**

- kernel uses **bitmap** to manage pids

- `ps aux | grep <proc_name>`

---

### tgid

- **tgid** primarily for multhreading

- *single thread* --> **tgid == pid**

- *multiple thread* --> same **tgid** but dif **pid**

---

*comm* --> name of the bin exec used to start the proc

*last exit code* --> `echo $?`

---

### Process relations

1. real_parent & parent

2. children

3. sibling

4. group_leader

---

### scheduling attributes

- *prio & static prio* --> prioriy of process, 1-99
`grep -E 'prio' /proc/<pid>/sched`

- **scheduling entitites**
    1. **se** --> normal process
    2. **rt** --> real-time process
    3. **dl** --> deadline process
`head /proc/<pid>/sched`

- **policy** --> information about scheduling policy
`cat /proc/<pid>/sched | grep policy`

- **rt_priority** --> prirority for rt (real-time process)
`grep rt_priority /proc/<pid>/sched`

---

### process limits

- kernel limits the resources to ensure fair memory allocation

- there are 16 types

- process --> `grep rt_priority /proc/<pid>/sched`

- kernel --> `ulimit -a`

---

### file descriptor table (fd)

0. stdin

1. stdout

2. stderr

- **fs** --> filesystem information

- **files** --> pointer @ fd

---

### signal descriptor (sd)

- **signal** --> all signals associated of process

- **sighand** --> all signal handlers of process

- **sigset_t blocked, real_blocked** --> masked || blocked signals

- **pending** --> generated but not delivered

- **sas_ss_sp** --> pointer to alternate stack for *sighand*

- **sas_ss_size** --> size of alternated stack for *sighand*

---

- kernel stack directly mapped to the physical memory

- top of kernel stack --> thread_info --> task_struct

- *guard pages* against stack overflow

---

### process creation

1. `init is` spawned

2. `init (pid 1)` inits configs, inits procs

* all the process are *children* of *init*

* `fork()`,`vfork()`,`clone()`, `exec`, `copy-on-write(COW)`

---

### linux support for threads

- *thread* --> flow of execution, 1 proc min 1 thread

- *light weight process (LWP)*

- *[kthreadd]*

---

### namespaces & cgroups

- **namespace** --> abstract, isolate & limit visibilty a group of procs have over various system entities, for ex.: `docker`

- **MNT namespace** --> filesystem mount points

- **UTS namespace** --> hostname & domain name

- **IPC namespace** --> System V IPC + POSIX

- **PID namespace** --> Process IDs

- **NET namespaces** --> network interface, routing tables, ports

- **CGROUP namespace** --> control group hierarchy
cgroups --> used to restrict resource allocations to eacch process group

---

## footnotes

- `#define current get_current()` --> preprocessor directive --> every time `current` is replaced with `get_current()`

---

## Last page:

1. 142

2. 36

---

## Source

1. Mastering Linux Kernel Development: A kernel developer's reference manual by Raghu Bharadwaj (Author)

2. Linux Kernel Programming by Kaiwan N Billimoria

