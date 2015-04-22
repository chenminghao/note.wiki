###保持ssh连接不断
`vim /etc/ssh/ssh_config`

>单位为秒

`ServerAliveInterval 30`

###scp

>远程主机copy到当前系统

`scp -P 22 xxx@XXX.XXX.XXX.XXX:/home/xxx/tmp/mysql-bin.001280 mysql-bin.001280`