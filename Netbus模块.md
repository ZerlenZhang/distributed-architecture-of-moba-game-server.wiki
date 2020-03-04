# Netbus提供监听协议端口和链接到指定地址的接口

## Netbus.TcpListen
* 监听Tcp协议端口,第二参数可以不传
* args:

   1. 监听端口 port : int
   2. 连接成功的回调 onConnected : function(session)

`Netbus.TcpListen(port, onConnected);`
## Netbus.WebsocketListen
* 监听websocket协议端口,第二参数可以不传
* args:

   1. 监听端口 port : int
   2. 有客户端链接成功的回调 onClientConnected : function(session)

`Netbus.WebsocketListen(port, onClientConnected);`
## Netbus.UdpListen
* 监听Tcp协议端口,第二参数可以不传
* args:

   1. 监听端口 port : int

`Netbus.UdpListen(port);
## Netbus.TcpConnect
* 使用Tcp协议链接到某个地址
* args:

   1. 主机IP ip : str
   2. 主机端口 port : int
   3. 链接回调 onConnected(err,session)
`Netbus.TcpConnect(ip,port,onConnect)`