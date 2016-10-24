# 常用命令
	$~: watch -d -n0 'netstat -atnp | grep ESTA'
	$~: ps -ef | grep fpm | awk '{print "-p " $2}' | xargs strace
	$~: netstat -ntpl/-apn