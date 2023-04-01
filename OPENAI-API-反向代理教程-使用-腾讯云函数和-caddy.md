腾讯云函数支持自定义运行时。

云函数假设 HTTP 处理程序监听 9000 端口

```textile
:9000 {
  @cors {
    method OPTIONS
    path /v1/chat/completions
  }
  respond @cors 200
  header @cors {
    Access-Control-Allow-Origin "*"
    Access-Control-Allow-Methods: "*"
    Access-Control-Allow-Headers: "*"
  }
  @post {
    method POST
    path /v1/chat/completions
  }
  reverse_proxy @post https://api.openai.com {
    header_up -*
    header_up Host {upstream_hostport}
    header_up User-Agent "curl/7.88.1"
    header_up Authorization {http.request.header.authorization}
    header_up Content-Type {http.request.header.content-type}
    header_down Access-Control-Allow-Origin "*"
  }
}
```

可以使用 Docker 将 Caddy 和配置文件打包成镜像，然后上传到云函数。注意，Caddy 版本需要在 `v2.6.5` 或以上版本，以便支持 `header_up -*` 这个写法。

```dockerfile
FROM caddy:latest

COPY ./Caddyfile /etc/caddy/Caddyfile

CMD ["caddy", "run", "--config", "/etc/caddy/Caddyfile"]
```

在腾讯云函数的设置中，有一个固定的公网 IP 地址。

设置并发数量、内存和超时时间，生成 800 个 tokens 大约需要 60 秒。

经过测试，可以正常稳定使用，但 `stream` 模式不可用，可能是因为腾讯云函数将 chunk 缓存，然后一起返回给客户端导致的。