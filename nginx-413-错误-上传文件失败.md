# 错误现象
上传文件时，返回 413错误，如下：
```
<html>
<head><title>413 Request Entity Too Large</title></head>
<body bgcolor="white">
<center><h1>413 Request Entity Too Large</h1></center>
<hr><center>nginx/1.10.3</center>
</body>
</html>
<!-- a padding to disable MSIE and Chrome friendly error page -->
<!-- a padding to disable MSIE and Chrome friendly error page -->
<!-- a padding to disable MSIE and Chrome friendly error page -->
<!-- a padding to disable MSIE and Chrome friendly error page -->
<!-- a padding to disable MSIE and Chrome friendly error page -->
<!-- a padding to disable MSIE and Chrome friendly error page -->
```
# 产生原因
上传文件的大小超出了 Nginx 允许的最大值，如果没有配置的话，默认是1M；
# 解决措施
修改Nginx的配置文件（一般是：nginx/nginx.conf），在 http{} 段中增大nginx上传文件大小限制 
```
#设置允许发布内容为64M
client_max_body_size 64M;
client_body_buffer_size 128k;
```
重启nginx
```
./nginx.exe -t
./nginx.exe -s reload
```