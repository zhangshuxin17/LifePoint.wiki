# 1. 开机大流程
* bootloader-kernel-filesystem

# 2. kernel-filesystem
* 通过传递内核参数 init=/sbin/init 等参数，告知kernel启动接受后，第一个执行的程序

# 3. init (filesystem)
*  目前主流一共有三种启动模式
* 1. sysVinit  2. systemd 3. upstart

