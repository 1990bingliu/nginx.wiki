### 使用nginx时sessionid不一致怎么办

通过nginx负载均衡器时，由于同一个http的请求，都有可能随机地到达多台应用服务器中的某一台，单机服务器下session变量都存在本地，可以随意获取，当多台服务器，session则无法共享。如何解决？

1. 方案一：通过共享内存session方案
可使用redis 或 memcached K/V服务器，将session都存在同一台服务器上。

2. 方案二：可通过nginx的配置ip_hash指令解决
nginx在负载均衡服务器配置指令区中，入加ip_hash指令，可使同一个http请求只到向同一个应服务器转发
```
upstream sxt{
	ip_hash;
	server 192.168.56.123:8080;
	server 192.168.56.124:8080;
	server 192.168.56.125:8080;
}
```