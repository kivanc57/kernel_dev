# kernel dev experimentation

## notes

### kernel dev

#### pregame

- Virtualbox Guest Additions

- `sudo apt update`

```bash
sudo apt install -y \
bison build-essential flex libncurses5-dev ncurses-dev \
libelf-dev libssl-dev tar util-linux xz-utils
```

```bash
sudo apt install -y \
 bc bpfcc-tools bsdextrautils \
 clang cppcheck cscope curl exuberant-ctags \
 fakeroot flawfinder \
 gnome-system-monitor gnuplot hwloc indent \
 libnuma-dev linux-headers-$(uname -r) linux-tools-$(uname -r) \
 man-db net-tools numactl openjdk-22-jdk openssh-server \
 perf-tools-unstable psmisc python3-distutils \
 rt-tests smem sparse stress sysfsutils \
 tldr-py trace-cmd tree tuna virt-what
```

or a [bash](https://github.com/PacktPublishing/Linux-Kernel-Programming_2E/blob/main/ch1/pkg_install4ubuntu_lkp.sh) script for dependencies

#### linux components


| **Must Have**       | **Optional**                       |
| ------------------- | ---------------------------------- |
| **Bootloader**      | **Device Tree Blob (DTB)**         |
| **Kernel**          | **initramfs / initrd**             |
| **Root Filesystem** | *(none required beyond the above)* |

---

#### kernel release

$`uname -mor`
-`6.8.0-87-generic`

*major.minor.\[.patchlevel]\[-EXTRAVERSION]*

- **release cycle**: *organic evolution* - *fingers & toes model(1-19)* 

---

#### linux kernel filesystem

- **kernel/** core kernel subsytem

- **mm/** memomery management (mm)

- **fs/** *virtual filesystem(vfs)* & indiv. filesys (btrfs, nfs, ntfs...)

- **block/** block i/o code path to vfs/fs

- **net/** rfcs, network protocol stack

- **ipc/** sysv, posix, etc.

- **sound/** advanced linux sound architecture (alsa)

- **virt/** *virtualization* code, **kernel virtual machine(kvm)*


#### kernel source trees

from least to most stable:

- linux-next

- prepatch, -rc || mainline

- stable or "vanilla" kernels

- distribution or LTS kernels

---

##### 1. **obtain linux: sources**
- [https://kernel.org/](https://kernel.org/)
- [https://mirrors.edge.kernel.org/pub/linux/kernel/](https://mirrors.edge.kernel.org/pub/linux/kernel/)
- [git clone https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git](git clone https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git)


##### 2. **extract src**
```bash
mkdir -p ~/kernels
tar xf ~/Downloads/linux-6.1.25.tar.xz \
 --directory=~/kernels/
export KSRC=~/kernels/linux-6.1.25
```


##### 3. **configure**
- version: `head Makefile`
- help: `make help`
- clean: `make mrproper`

1. **starting point:** using dist config

```bash
`make defconfig`
`ls -l .config` if {!.config => `cp /boot/config-$(uname -r) ${KSRC}/.config`
`make helpnewconfig`
```
2. **starting point:** via localmodconfig (based on host kernel & compact)

```bash
lsmod > /tmp/lsmod.now
cd ${KSRC}
make LSMOD=/tmp/lsmod.now localmodconfig
```

- kconfig & kbuild
```bash
obj-$(CONFIG_FOO) += FOO.o
obj-y += FOO.o # build the feature FOO into the kernel image
obj-m += FOO.o # build the feature FOO as a discrete kernel module (a
# foo.ko file)
<if CONFIG_FOO is null> # do NOT build feature FOO
```

- **tuning kernel** `make menuconfig` & `scripts/config --{enable/disable} IKCONFIG -s IKCONFIG_PROC`

- **dif changes** `scripts/diffconfig .config.old .config`

- **[kernel-hardening-checker](https://github.com/a13xp0p0v/kernel-hardening-checker)**

- `CONFIG_DEBUG_INFO_BTF=y`, `CONFIG_WERROR=y`


##### 4. building kernel image and modules
```bash
sudo systemctl isolate multi-user.target
nproc
cd ${KSRC}
(perf stat) make -j(number of proc * 2) 2>&1 | tee out.txt

# checking files
ls -lh vmlinux System.map
ls -lh arch/x86/boot/bzImage
file arch/x86/boot/bzImage
make kernelrelease kernelversion image_name
```


##### 5. **install kernel modules**
```bash
cd ${KSRC}
find . -name "*.ko"

#default dir
sudo make modules_install

#custom dir
export KMODS_DIR=custom_dir
make INSTALL_MOD_PATH=${KMOD_DIR} modules_install
```


##### 6. **generating iniframs image and GRUB setup**
```bash
sudo make install
```
* initiates `install.sh` -> cp files({config,System.map,initrd.img,vmlinuz}-(``$uname -r`)) to /boot/

`initfram`
- middle-man of kernel boot & user mode
- allows to run user apps (for exp.: temp root, modules, disk encryption) before root filesystem init


##### 7. **customize GRUB menu**
```bash
sudo cp /etc/default/grub /etc/default/grub.orig
sudo nvim /etc/default/grub
GRUB_HIDDEN_TIMEOUT_QUIET=false
GRUB_TIMEOUT=3
GRUB_TIMEOUT_STYLE=menu
#GRUB_HIDDEN_TIMEOUT=1
sudo update-grub
reboot
```

```bash
#choose a kernel
grep menuentry /boot/grub/grub.cfg
sudo nvim /etc/default/grub
GRUB_DEFAULT="Ubuntu, with Linux 6.17.8-lkp-kernel"
sudo update-grub
reboot
```

**check selected kernel** `uname -mor`
**check installed kernels** `dpkg --list | grep linux-image`

---

#### loadable kernel module (LKM)

- ensures modularity/isolation @ changes, no need to rebuild & reboot

- insert via: `insmod`

- `modinfo <module-name>` || `systool -m <module-name>`


| Entry Point / Constructor | Exit Point / Destructor |
|---------------------------|------------------------|
| `module_init(<modulename>_init);` | `module_exit(<modulename>_exit);` |
| `static int __init <modulename>_init(void);` | `static void __exit <modulename>_exit(void);` |


- 0/-E convention

- **how?**

1. create scripts

2. (optional) create&init `make`

3. setup with -> `lkm <module-name>`

4. insert -> `sudo insmod ./<module-name>.ko`

5. check -> last syscall `echo $?` || kernel journal `sudo dmesg` || `journalctl -k`

6. `sudo rmmod <module-nmae>`

7. (optional) make clean

---

#### printk()

- kernel rep of `printf()`

- `printk(KERN_INFO "Hello, world\n");` || better: `pr_foo("<format-str>, vars...")` & `dev*()`

---

### Linux OS

#### processes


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

#### virtual address

- OS must make sure that memory allocation of every process is protected, therefore **kernel** exists.

- kernel provides a level of abstraction between process and the physical memory called **virtual address space**.

- **virtual address space** 

1. process' illusion --> each process has the whole memory address
2. bound by the architecture --> **32-bit** || **64-bit**
3. coordinated by kernel's memory manager + CPU's MMU
4. divided into **user space** and **kernel space**

- `cat /proc/<pid>/maps`

---

#### kernel space & user space

- **apps run** --> CPU @ *user space*, \w `API`s, `glibs`, `glibc` - GNU lib for C, *syscalls* to access kernel

- **kernel service** --> CPU switch to *kernel space (privileged mode)*, through APIs, syscalls, back CPU @ *user space*

---

#### process descriptors

- each process is assigned with a data struct *process descriptor*

- `struct task_struct` - `<linux/sched.h>`

- `cat /proc/<pid>/status`

---

#### state

0. task_running 

1. task_interruptable

2. task_uninterruptable

4. task_stopped

8. task_traced

- `cat /proc/<pid>/status | grep State`

---

#### pid

- **unique process identifier**

- kernel uses **bitmap** to manage pids

- `ps aux | grep <proc_name>`

---

#### tgid

- **tgid** primarily for multhreading

- *single thread* --> **tgid == pid**

- *multiple thread* --> same **tgid** but dif **pid**

---

*comm* --> name of the bin exec used to start the proc

*last exit code* --> `echo $?`

---

#### Process relations

1. real_parent & parent

2. children

3. sibling

4. group_leader

---

#### scheduling attributes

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

#### process limits

- kernel limits the resources to ensure fair memory allocation

- there are 16 types

- process --> `grep rt_priority /proc/<pid>/sched`

- kernel --> `ulimit -a`

---

#### file descriptor table (fd)

0. stdin

1. stdout

2. stderr

- **fs** --> filesystem information

- **files** --> pointer @ fd

---

#### signal descriptor (sd)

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

#### process creation

1. `init is` spawned

2. `init (pid 1)` inits configs, inits procs

* all the process are *children* of *init*

* `fork()`,`vfork()`,`clone()`, `exec`, `copy-on-write(COW)`

---

#### linux support for threads

- *thread* --> flow of execution, 1 proc min 1 thread

- *light weight process (LWP)*

- *[kthreadd]*

---

#### namespaces & cgroups

- **namespace** --> abstract, isolate & limit visibilty a group of procs have over various system entities, for ex.: `docker`

- **MNT namespace** --> filesystem mount points

- **UTS namespace** --> hostname & domain name

- **IPC namespace** --> System V IPC + POSIX

- **PID namespace** --> Process IDs

- **NET namespaces** --> network interface, routing tables, ports

- **CGROUP namespace** --> control group hierarchy
cgroups --> used to restrict resource allocations to eacch process group

---

## sidenotes

- `#define current get_current()` --> preprocessor directive --> every time `current` is replaced with `get_current()`

- *run latest stable update {LTS}*

- suitable arch -> x86_64

- used Kconfig + Kbuild frameworks

- Loadable Kernel Module (LKM)

- UEFI over BIOS

---

## Last page:

1. Mastering Linux Kernel Development: 142

2. Linux Kernel Programming, Second Edition: 201

3. Hands-On System Programming With Linux:

---

## Resource

1. [Mastering Linux Kernel Development: A kernel developer's reference manual by Raghu](https://www.oreilly.com/library/view/mastering-linux-kernel/9781785883057/)

2. [Linux Kernel Programming, Second Edition by Kaiwan N Billimoria](https://www.packtpub.com/en-us/product/linux-kernel-programming-9781803232225)

3. [Linux-Kernel-Programming_2E](https://github.com/PacktPublishing/Linux-Kernel-Programming_2E/)

4. [Easy way to SSH into VirtualBox machine | any OS](https://dev.to/developertharun/easy-way-to-ssh-into-virtualbox-machine-any-os-just-x-steps-5d9i)

5. [Hands-On System Programming with Linux](https://www.oreilly.com/library/view/hands-on-system-programming/9781788998475/)

6. [Hands-on-System-Programming-with-Linux](https://github.com/PacktPublishing/Hands-on-System-Programming-with-Linuxha)
