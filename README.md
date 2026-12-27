# go-httpmock

前端联调时后端接口还没好，自己写个临时服务又得敲好几行代码。

## 用法

先创建 `mock.json`：
```json
{
  "name": "test-api",
  "port": 8888,
  "rules": [
    {"method": "GET", "path": "/api/health", "status": 200, "body": "{\"ok\":true}"},
    {"method": "POST", "path": "/api/users", "status": 201, "body": "{\"id\":1}"}
  ]
}
```

然后启动：
```
go-httpmock -c mock.json
go-httpmock -c mock.json -port 9999
```
