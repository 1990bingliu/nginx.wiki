# 配置upstream后，出现301转跳
nginx.conf 配置如下：
```
upstream test.local {
  server 192.168.x.x;
}

server {
   # ...
   location /ab/ {
   proxy_pass http://test.local/;
   }
}
```
请求接口`test.local/ab`时，总是会出现301转跳，当websocket js发出的请时，遇到301则立即停止不请求了。

问题在哪里呢？ 问题出现在`test.local/ab`，接口应与配置的接口保持一样,不可多'/'，也不可少'/'。
解决措施：请求接口应用`test.local/ab/`，或配置改为'/ab/'
