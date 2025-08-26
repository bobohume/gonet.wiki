# Stub概念
  * 游戏分布式开始讨论( [分布式发展史](https://zhuanlan.zhihu.com/p/557291279))
  * gonet里面全部gm负责player以外的其他全部玩法,gm无需关注他运行的是那个模块,他可能是mail,org,socail,team.根据分布式算法会负载均衡到具体服务器
    cluster.MGR.SendMsg(rpc.RpcHead{Id: accountId}, "gm<-AccountMgr.Account_Login", accountName, accountId, socketId, l.GetRpcHead(ctx).SrcClusterId, key)  如上面 gm会有AccountMgr模块, 其他服只要向这样就会往集群AccountMgr某块发送信息

    cluster.MGR.SendMsg(rpc.RpcHead{Id: accountId}, "gm<-Org.AddOrg", accountName, accountId, socketId, l.GetRpcHead(ctx).SrcClusterId, key)  如上面 gm会有Org模块, 其他服只要向这样就会往集群AccountMgr某块发送信息
    
    这样看起来gonet有微服务的味道
  * 当AccountMgr模块单机性能不佳,这时候要考虑游戏内部分布式,水平切分数据
    看下gonet.yaml 中的 配置
stub:

  gm_count: 1  //一台机器最多运行多少个stub(比如想一台机器运行一个stub就填1,比如10核,我开10个stub)

  stub_count:

    //ActorName -> stub_count

    PlayerMgr: 10  //(10我想这个stub分布再十台机器,我又不需要关心发到那台机器上,用起来和面一样) 

    AccountMgr: 10

    ChatMgr: 1

    AccountMgr stub的rpc  和单机那会一样cluster.MGR.SendMsg(rpc.RpcHead{Id: accountId}, "gm<-AccountMgr.Account_Login", accountName, accountId, socketId, l.GetRpcHead(ctx).SrcClusterId, key),Id作为分布式算法的依据,会到指定集群上去

## stub 高可用模式
    默认情况下，比如机器又12台,我实际开了10台stub,那两外2台stub会进入备用模式,这时候主stub挂掉了,当lease周期结束,备用机器会变成主stub
