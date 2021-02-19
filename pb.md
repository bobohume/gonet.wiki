[pb模块](https://github.com/bobohume/gonet/tree/master/server/message)，定义proto文件，框架内，对外用的消息，采用pb

遵从如下消息包头

前四位包体大小,再四位protobuf name 的 crc，中间protobuf字节流

//另外支持特殊结束标志,前四位 protobuf name 的 crc，中间protobuf字节流， 尾部+结束标志💞♡ (结束标志也可以自己定义在base.TCP_END控制)（搜索tcp粘包特殊结束标志）

# ipacket

用于注册消息防火墙,以及转发规则