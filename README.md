# 🧠 Syscall Logger Kernel Module

## 📄 Overview
`syscall_logger` is a Linux kernel module that logs specific system call invocations using **kprobes**.  
It monitors the `openat()` and `execve()` syscalls, printing the process name and PID whenever they are invoked.  
The module demonstrates safe probe registration and clean unloading — key aspects of kernel module development.

---

## ⚙️ Features
- Logs `openat()` and `execve()` system calls in real-time.
- Displays the syscall name, process ID (PID), and process name.
- Demonstrates safe kernel module initialization and unloading.
- Useful for learning **Linux kernel instrumentation** and **system call tracing**.

---

## 🧩 Files Included
| File | Description |
|------|--------------|
| `syscall_logger.c` | Main kernel module source code |
| `Makefile` | Build file to compile the kernel module |
| `README.md` | Project documentation (this file) |

---

## 🛠️ Requirements
- Linux system with kernel headers installed  
- GCC and Make tools  
- Root privileges (`sudo`)  
- Tested on Ubuntu 22.04 / WSL2 (Kernel 5.x–6.x)

---

## 🔧 screenshort

![WhatsApp Image 2025-11-07 at 5 17 15 PM](https://github.com/user-attachments/assets/848892c9-c202-49ec-a570-f14ac0e2ddb6)

## Kernel Space vs User Space

Aspect	Kernel Space	User Space
Definition	Part of memory where the kernel executes and manages system resources.	Memory area where user applications run.
Access	Full access to hardware and system memory.	Restricted access; uses system calls to interact with kernel.
Privilege Level	Runs in ring 0 (privileged mode).	Runs in ring 3 (unprivileged mode).
Crash Impact	Kernel crash may freeze or reboot the entire system.	Crash affects only the process.
Examples	Kernel modules, device drivers, process scheduler.	Applications like browsers, editors, shells.
