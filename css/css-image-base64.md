表现

	网页上有些图片的src或css背景图片的url后面跟了一大串字符
	
比如

	background-image:url(data:image/png;base64,
	iVBORw0KGgoAAAANSUhEUgAAAAEAAAAkCAYAAABIdFAMAAAAGXR
	FWHRTb2Z0d2FyZQBBZG9iZSBJbWFnZVJlYWR5ccllPAAAAHhJRE
	FUeNo8zjsOxCAMBFB/KEAUFFR0Cbng3nQPw68ArZdAlOZppPFIB
	hH5EAB8b+Tlt9MYQ6i1BuqFaq1CKSVcxZ2Acs6406KUgpt5/　
	LCKuVgz5BDCSb13ZO99ZOdcZGvt4mJjzMVKqcha68iIePB86G
	AiOv8CDADlIUQBs7MD3wAAAABJRU5ErkJggg%3D%3D)	

在上面的Data URI中，data表示取得数据的协定名称，image/png 是数据类型名称，base64 是数据的编码方法，逗号后面就是这个image/png文件base64编码后的数据。

Data URI scheme支持的类型有

	data:,文本数据
	data:text/plain,文本数据
	data:text/html,HTML代码
	data:text/html;base64,base64编码的HTML代码
	data:text/css,CSS代码
	data:text/css;base64,base64编码的CSS代码
	data:text/javascript,Javascript代码
	data:text/javascript;base64,base64编码的Javascript代码
	data:image/gif;base64,base64编码的gif图片数据
	data:image/png;base64,base64编码的png图片数据
	data:image/jpeg;base64,base64编码的jpeg图片数据
	data:image/x-icon;base64,base64编码的icon图片数据

好处
	
	节省了一个 HTTP 请求
	
坏处
	
	浏览器不会缓存这种图像。