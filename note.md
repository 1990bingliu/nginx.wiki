# 一个巨大的坑
用 nginx代理ws连接rosbridge，无论怎么连也连不上，但不经过nginx反向代理，直接js创建websocket，则可连通。

尝试了n多办法，几乎崩溃，一直返回404，最终找到解决办法:

* 在网找了n多案例，一一失败告终
* 怀疑rosbridge的ws限制了，于是自己搭建了一个ws，测试一下，果然可以用nginx联通自己搭建的（windows apache php搭建）。 猜测是rosbridge限制了nginx的代理，但是，不好验证猜测。 
* 最后把注意力集中到404这个状态，测试会不会nginx在代理ws时，转发的URL错了呢？于是，做了测试，直接在浏览器下输入一个错误的url，立即返回404，并带有nginx相关的内容。但是，虽然状态码一样，但是内容不太一样。 于是，在url后随便加点ind.html。

奇迹发生了，复现在错误，以为找到问题：nginx转发ws时，带上了默认主页index.html？ 于是立即单独创建一个干净server{}，只用做ws代理，果然连通了~！！！（至此，有了一个备选方案了）
难到，只能独立两个server？ 不能通过同一个端口号？ 这不科学啊？于是继续摸索（这是一条艰辛的路啊~~~），发现，server不能带一点目录，否则就会连不通，这也不科学啊，难道网上的案例都是假的？ 于是不死心，再搜百度。 

终于，找到了根本原因：网上的案例都是OK的，基本配置都是对的。唯一唯一唯一要注意的是，nginx.conf配置指令的大小写的问题。
rosbridge是在linux下的，对大小写敏感。而win对大小写敏感。这也是为什么 我用windows搭建的ws服务器可连通，而对rosbridge的 ws却连不通。

# 上结论了
ws服务器安装在windows下，则nginx.conf `proxy_set_header Connection 'upgrade';` 没有问题
ws服务器安装在linux下，则nginx.conf `proxy_set_header Connection 'Upgrade';`

但是，后来又发现问题，并不是这个大小写的问题，而是 `proxy_pass http://you_ws_server/` 最后那个'/'很重要，反复测试后，发现必须要用'/' 方可正常访问ws，否则，会报404
