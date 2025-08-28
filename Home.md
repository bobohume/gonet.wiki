这里是一个文档的目录。欢迎大家修改本 Wiki。

# **基础内容**
* [actor](https://github.com/bobohume/gonet/wiki/acotr)
* [rpc](https://github.com/bobohume/gonet/wiki/rpc)
* [network](https://github.com/bobohume/gonet/wiki/network)
* [cluster](https://github.com/bobohume/gonet/wiki/common-cluster)
* [common](https://github.com/bobohume/gonet/wiki/common)
* [db](https://github.com/bobohume/gonet/wiki/db) 
* [stub集群](https://github.com/bobohume/gonet/wiki/stub)
* [mpsc](https://github.com/bobohume/gonet/wiki/mpsc)

# **拓展模块**
* [raft](https://github.com/bobohume/gonet/wiki/raft)
* [pb](https://github.com/bobohume/gonet/wiki/pb)
* [hashring](https://github.com/bobohume/gonet/wiki/base-hashring)
* [vector](https://github.com/bobohume/gonet/wiki/base-vector)
* [红黑树map](https://github.com/bobohume/gonet/wiki/base-map)
* [寻路](https://github.com/bobohume/gonet/wiki/%E5%AF%BB%E8%B7%AF%E6%A8%A1%E5%9D%97)
* [ai行为树状态机](https://github.com/bobohume/gonet/wiki/common)
* [tool](https://github.com/bobohume/gonet/wiki/tool)
* [安全](https://github.com/bobohume/gonet/wiki/%E5%AE%89%E5%85%A8)

# **服务器架构**
* 架构

# **分布式集群**
* account账号服务，提供注册账号，登录校验，集群服务
* natgate网关服务，对外连接，消息防火墙，对内消息转发，集群服务
* world世界服务，所有逻辑，集群服务
* login 登陆服，网关负载以及a，b版本切换
* 第三方中间件：etcd分布式服发现，redis分布式缓存，nats分布式消息队列。

# **客户端**
[客户端](https://github.com/bobohume/gonet-client)c++/lua/js/ts/go

# 其他
* [pb协议生成](https://github.com/bobohume/gonet/wiki/pb%E5%8D%8F%E8%AE%AE%E7%94%9F%E6%88%90)
* [启动](https://github.com/bobohume/gonet/wiki/%E5%90%AF%E5%8A%A8)
