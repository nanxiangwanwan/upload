# go-upload

**Version: v1.8.4**

轻量 Go 文件上传 + 带签名静态资源服务器。

## 安装

Linux（默认）：

```bash
curl -fsSL https://raw.githubusercontent.com/nanxiangwanwan/upload/master/install.sh | sh
```

Mac（自动识别 Apple 芯片或 Intel 芯片）：

```bash
curl -fsSL https://raw.githubusercontent.com/nanxiangwanwan/upload/master/install.sh | sh -s -- -os mac
```

也可以通过 `-os linux` 显式指定 Linux。使用管道时需要 `sh -s --` 才能传递参数。

查看版本：

```bash
upload version
```

## 配置

```env
ADDR=:8080
UPLOAD_PATH=/upload
REQUIRE_TYPE_SIZE=false
MD5_KEY=your-secret-key
TIME_EXPIRE=300
UPLOAD_TYPES=*
MAX_UPLOAD_SIZE=1048576
IP_WHITELIST=
TRUST_PROXY=false
```

### UPLOAD_PATH

上传接口路径可配置，默认：

```env
UPLOAD_PATH=/upload
```

例如：

```env
UPLOAD_PATH=/file/upload
```

## 上传

上传 Header：

```text
RESTIME: Unix 秒级时间戳
RESSIGN: 签名
RESPATH: 可选上传目录
RESTYPE: 可选类型规则
RESSIZE: 可选最大字节数
FILE_NAME: 可选最终资源文件名，不参与签名；同名资源存在时覆盖
```

`RESDATA` 已从上传接口删除。

上传签名：

```text
RESSIGN = md5(MD5_KEY + RESTIME + RESTYPE + RESSIZE)
```

如果 `RESTYPE`、`RESSIZE` 都为空：

```text
RESSIGN = md5(MD5_KEY + RESTIME)
```

例如：

```text
RESTYPE=.jpg,.png
RESSIZE=5242880
```

签名：

```text
md5(MD5_KEY + RESTIME + ".jpg,.png" + "5242880")
```

### RESTYPE

`RESTYPE` 非空时，本次上传使用它检查文件扩展名，并覆盖服务器配置：

```env
UPLOAD_TYPES
```

支持：

```text
.jpg,.jpeg,.png
```

也支持：

```text
*
```

### RESSIZE

`RESSIZE` 非空时，本次上传使用它作为文件最大字节数，并覆盖：

```env
MAX_UPLOAD_SIZE
```

例如 5 MiB：

```text
RESSIZE=5242880
```

### REQUIRE_TYPE_SIZE

默认：

```env
REQUIRE_TYPE_SIZE=false
```

`RESTYPE`、`RESSIZE` 可以不传。

如果：

```env
REQUIRE_TYPE_SIZE=true
```

上传必须同时携带：

```text
RESTYPE
RESSIZE
```

少一个都会返回 `400`。

## 上传示例

```bash
MD5_KEY='your-secret-key'
RESTIME=$(date +%s)
RESTYPE='.jpg,.png'
RESSIZE='5242880'
RESPATH='users/avatar'
RESSIGN=$(printf '%s' "${MD5_KEY}${RESTIME}${RESTYPE}${RESSIZE}" | md5sum | awk '{print $1}')

curl -X POST 'http://127.0.0.1:8080/upload' \
  -H "RESTIME: ${RESTIME}" \
  -H "RESSIGN: ${RESSIGN}" \
  -H "RESTYPE: ${RESTYPE}" \
  -H "RESSIZE: ${RESSIZE}" \
  -H "RESPATH: ${RESPATH}" \
  -F 'file=@./photo.jpg'
```

返回：

```json
{
  "code": 0,
  "message": "成功",
  "data": {
    "path": "/res/users/avatar/xxxx.jpg",
    "size": 12345,
    "url": "/res/users/avatar/xxxx.jpg"
  }
}
```

## 静态资源访问

资源访问规则保持不变：

```text
RESSIGN = md5(MD5_KEY + RESTIME + data)
```

如果 URL 中存在 `path` 参数：

```text
RESSIGN = md5(MD5_KEY + RESTIME + data + 资源完整路径)
```

例如：

```text
/res/users/avatar/a.jpg?time=1786663600&data=user-1&path=1&sign=xxxx
```

## Go 代理工具

模块：

```bash
go get github.com/nanxiangwanwan/upload
```

包名：

```go
package zupload
```

Gin 可以直接：

```go
err := zupload.Proxy(
    c.Writer,
    c.Request,
    "http://127.0.0.1:8080",
    "/res/users/avatar/a.jpg",
    "your-md5-key",
)
```

## 编译

```bash
./build.sh
```

生成：

```text
dist/upload-linux-amd64
dist/upload-linux-arm64
dist/upload-darwin-amd64
dist/upload-darwin-arm64
dist/upload-windows-amd64.exe
dist/SHA256SUMS
```


### 上传中转 / Upload proxy

标准库：

```go
err := zupload.UploadProxy(
    w,
    r,
    "http://127.0.0.1:8080/upload",
    "users/avatar",
    ".jpg,.png",
    "5242880",
    "your-md5-key",
)
```

Gin：

```go
err := zupload.UploadProxy(
    c.Writer,
    c.Request,
    "http://127.0.0.1:8080/upload",
    "users/avatar",
    ".jpg,.png",
    "5242880",
    "your-md5-key",
)
```

函数会自动生成：

```text
RESTIME
RESSIGN = md5(MD5_KEY + RESTIME + RESTYPE + RESSIZE)
```

并把 `path` 转成 `RESPATH` Header，前端上传的 multipart Body 会直接流式转发到资源服务器。


## 路由列表

直接执行：

```bash
upload
```

会读取当前目录的 `.env`，并显示实际路由：

```text
go-upload v1.8.4 路由列表

/upload          上传图片
/res/*           资源路由
/health          状态检查
```

如果 `UPLOAD_PATH` 配置为其他路径，上传路由会显示配置后的真实路径。


## 无参数命令输出

直接执行：

```bash
upload
```

会依次打印：

```text
go-upload v1.8.4 路由列表

/upload          上传图片
/res/*           资源路由
/health          状态检查

go-upload v1.8.4 命令列表

upload                       显示路由、命令和配置说明
upload start [-config .env]  启动服务
upload config                显示配置说明
upload init [文件路径]        生成默认配置文件
upload version               查看版本

go-upload v1.8.4 配置参数说明
...
```


## FILE_NAME

上传时可以额外携带：

```text
FILE_NAME: avatar.jpg
```

规则：

- `FILE_NAME` 不参与签名验证。
- 上传签名仍然是：

```text
md5(MD5_KEY + RESTIME + RESTYPE + RESSIZE)
```

- 如果传了 `FILE_NAME`，资源直接使用该名称保存。
- 同一 `RESPATH` 下已经存在同名文件时，直接覆盖。
- 没传 `FILE_NAME` 时，继续使用随机文件名。
- `FILE_NAME` 只能是文件名，不能包含 `/`、`\\` 或 `../` 等目录路径。
- 文件类型校验按最终保存文件名的扩展名判断。
- `UploadProxy` 会自动透传调用方请求中的 `FILE_NAME` Header。

示例：

```bash
curl -X POST 'http://127.0.0.1:8080/upload' \
  -H "RESTIME: ${RESTIME}" \
  -H "RESSIGN: ${RESSIGN}" \
  -H "RESPATH: users/avatar" \
  -H "FILE_NAME: avatar.jpg" \
  -F 'file=@./photo.jpg'
```

最终资源：

```text
/res/users/avatar/avatar.jpg
```
