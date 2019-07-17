1. `set follow-fork-mode [parent|child]`

2. `set detach-on-fork [on|off]`

on: 断开调试follow-fork-mode指定的进程。
off: gdb将控制父进程和子进程。follow-fork-mode指定的进程将被调试，另一个进程置于暂停（suspended）状态。

3. Attach子进程

4. GDB wrapper

使用一个另一个文件替换目标文件

5. set follow-fork-mode child + main断点

main函数的断点将被子进程继承(毕竟main是任何程序的入口)。

6. set follow-fork-mode child + catch exec

7. info inferiors/inferiors inferiors

设置set detach-on-fork off/set follow-exec-mode new。

If you choose to set `detach-on-fork' mode off, then gdb will retain control of all forked processes (including nested forks). You can list the forked processes under the control of gdb by using the info inferiors command, and switch from one fork to another by using the inferior command.

- https://sourceware.org/gdb/onlinedocs/gdb/Forks.html
- https://www.ibm.com/developerworks/cn/linux/l-cn-gdbmp/index.html
- https://www.cnblogs.com/zhenjing/archive/2011/06/01/gdb_fork.html