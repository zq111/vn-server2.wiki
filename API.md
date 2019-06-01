localhost:9001/soso/create 建表 只能运行一次 GET

localhost:9001/soso/server/add 添加服务器 POST context=json

```

{
	"id":1,
	"serverIp":"192.168.1.1",
	"serverLoad":0,
	"serverPort":7777,
	"serverPass":"pass",
	"serverMethod":"mmmm"
}

```
localhost:9001/soso/server/connect?serverIp=192.168.1.1 连接 GET

localhost:9001/soso/server/disconnect?serverIp=192.168.1.1 断开 GET

localhost:9001/soso/server/ip 获得一个IP GET





