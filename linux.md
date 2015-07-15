###保持ssh连接不断
`vim /etc/ssh/ssh_config`

>单位为秒

`ServerAliveInterval 30`

###io性能查看
`sudo apt-get install sysstat`

1. iostat -x 3 5 每隔3秒 输出一次全统计信息，一共5次

2. %util:          一秒中有百分之多少的时间用于 I/O 操作

###软链接
>就是一个快捷方式

`ln -s /var/www/cmh/jdk1.6.0_29 /var/www/cmh/jdk`

###scp

>远程主机copy到当前系统

`scp -P 22 xxx@XXX.XXX.XXX.XXX:/home/xxx/tmp/mysql-bin.001280 mysql-bin.001280`

###too many open files

> ulimit -a

* 不同帐号之间时无法共享设置的
`su - userabc`

`lsof -n|awk '{print $2}'|sort|uniq -c|sort -nr|more`

`cd /proc/进程id/fd `

`ls |wc -l`

`lsof -p 22421|wc -l `

`cat /proc/进程id/limits`