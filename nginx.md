nginx一些内容收集

扩展阅读

1. [nginx开发从入门到精通](http://tengine.taobao.org/book/index.html)


1. 基本命令

	* nginx -s stop
	* nginx -s quit
	* nginx -s reopen
	* nginx -s reload
	
2. nginx配置文件路径

	/usr/local/nginx/conf/nginx.conf
	
3. 指令上下文

当前nginx支持的几个指令上下文：

	1. main: nginx在运行时与具体业务功能（比如http服务或者email服务代理）无关的一些参数，比如工作进程数，运行的身份等。
	2. http: 与提供http服务相关的一些配置参数。例如：是否使用keepalive啊，是否使用gzip进行压缩等。
	3. server: http服务上支持若干虚拟主机。每个虚拟主机一个对应的server配置项，配置项里面包含该虚拟主机相关的配置。在提供mail服务的代理时，也可以建立若干server.每个server通过监听的地址来区分。
	4. location: http服务中，某些特定的URL对应的一系列配置项。
	5. mail: 实现email相关的SMTP/IMAP/POP3代理时，共享的一些配置项（因为可能实现多个代理，工作在多个监听地址上）。
	

