# rpc
  rpc模块附上性能测试
 请单元测试下 [rpc的性能代码](https://github.com/bobohume/gonet/blob/master/rpc/rpc_benchmark_test.go)
   
    测试性能如下:测试100万次压一个长度为25的数组
    
    go test -v client_test.go
    
    === RUN   TestJson          //json加密
   
    --- PASS: TestJson (1.41s)
   
    === RUN   TestUJson         //json解密
   
    --- PASS: TestUJson (8.11s)
    
    === RUN   TestPB            //pb加密
    
    --- PASS: TestPB (0.41s)
    
    === RUN   TestUPB           //pb解密
    
    --- PASS: TestUPB (0.58s)
    
    === RUN   TestRpc           //rpc加密
    
    --- PASS: TestRpc (0.62s)
    
    === RUN   TestURpc          //rpc解密
    
    --- PASS: TestURpc (0.53s)