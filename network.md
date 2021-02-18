# network
包含socket管理模块，包含tcp和webscoket协议

其中serversocket为client连接管理者，clentsocket为client连接。

前缀带web为websocket。

其中CLIENT_CONNECT，SERVER_CONNECT区别对待，一个对外连接，一个服务器对内连接，区别在于阻塞发送，对外不阻塞，超过最大缓冲队列发送失败。

network websocket.zip支持第三方websocket库，本身是官方原生模块

