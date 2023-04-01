反向代理是指在服务器端设置软件将 `/v1/chat/completions` 的请求反向代理到`https://api.openai.com/`。通过使用这种方法，可以避免 IP 被 OPENAI 封禁，并且多人共享的情况也可以得到有效解决。

[chatgpt-api-web](https://github.com/heimoshuiyu/chatgpt-api-web) 只是一个网页，不关心后端在哪里。因此，只要指定 key 和 api 端点即可通过反向代理访问 OPENAI。例如可以使用部署在 AWS Lambda 上的后端: [https://heimoshuiyu.github.io/chatgpt-api-web/?key=miku&api=https%3A%2F%2Flqiczgsk5q7u4taikle2bbpi4e0tzogo.lambda-url.us-east-1.on.aws%2F&mode=fetch](https://heimoshuiyu.github.io/chatgpt-api-web/?key=miku&api=https%3A%2F%2Flqiczgsk5q7u4taikle2bbpi4e0tzogo.lambda-url.us-east-1.on.aws%2F&mode=fetch)

## 使用 Caddy 反向代理

这个很简单，只需要在服务器的 Caddy 配置文件中添加几行

```textile
example.com {
    reverse_proxy /v1/chat/completions https://api.openai.com {
        header_up Host {upstream_hostport}
    }
}
```

我之所以非常喜欢 Caddy 主要就是因为 Caddyfile 的语法非常简单，以至于我可以将整个配置文件倒着背出来。

接下来在 [chatgpt-api-web](https://github.com/heimoshuiyu/chatgpt-api-web) 的设置中将 API Endpoint 替换成自己的服务器地址。

![](image/setting.webp)

### 跨域请求

对于非常规的跨域请求（特指 **非简单跨域请求**），需要通过发送 method 为 `OPTIONS` 的预检请求来询问服务器能够接收哪些方法和头字段。默认情况下，Caddy 会将该请求转发到 OPENAI，然后 OPENAI 会返回正确的结果。然后 Caddy 再将结果返回给客户端，可以正常工作，只是稍微有点慢，因为浏览器必须在拿到预检请求的结果之后才能真正发起 API 请求。

可以让 Caddy 直接返回预检请求，从而处理这个问题。

```textile
example.com {
    @cors {
        method OPTIONS
        path /v1/chat/completions
    }
    respond @cors 200
    header @cors {
        Access-Control-Allow-Origin: "*"
        Access-Control-Allow-Methods: "*"
        Access-Control-Allow-Headers: "*"
    }
}
```

### 隐藏所有额外的请求头

随着我分享的链接越来越多，不断出现账号被封的情况。初步猜测是因为 HTTP 请求中多余的 headers，让 OPENAI 发现了这些请求来自中国大陆或者来自大量的不同客户端。

目前的发送 API 请求的路径是：

```textile
网页 -> Cloudflare -> VPS -> OPENAI
```

在各个环节抓包发现：

- 微信添加了 `X-Forwarded-For`

- 不同浏览器设置了不同的 `User-Agent`

- 由于跨域请求和其他什么乱七八糟的网页东西添加了 `Origin`，`Referer` 和 `Sec-Fetch-*`

- Cloudflare 添加了 `Cdn-*` 和 `cf-*`

- Caddy 添加了几个 `X-Forwarede-*`

其他客户端或 CDN 可能会添加其他的不同请求头。虽然未知的请求头是无害的，但仍然有被封禁的风险。

从 `v2.6.5` 版本开始，可以使用 `-*` 语法保留特定的请求头。**请注意，写这篇教程的时候 `v2.6.5` 还未 release**

```textile
example.com {
    reverse_proxy /v1/chat/completions https://api.openai.com {
        header_up -*
        header_up Host {upstream_hostport}
        header_up Authorization {http.request.header.authorization}
        header_up Content-Type {http.request.header.content-type}
    }
}
```

### 完整配置文件

下面是我正在使用的完整 Caddyfile 配置文件内容。具体细节请参考 [Caddy 文档](https://caddyserver.com/docs/caddyfile/directives)。

```caddyfile
example.com {
  reverse_proxy /v2ray 127.0.0.1:2333

  handle /your/secret/api/path {
    rewrite /your/secret/api/path /v1/chat/completions
    @cors {
        method OPTIONS
    }
    header @cors {
        Access-Control-Allow-Origin: "*"
        Access-Control-Allow-Methods: "*"
        Access-Control-Allow-Headers: "*"
    }
    @post {
      method POST
    }
    reverse_proxy @post https://api.openai.com {
      header_up -*
      header_up User-Agent "Deno/1.31.2"
      header_up Host {upstream_hostport}
      header_up Authorization "Bearer sk-xxx (your TOKEN here)"
      header_up Content-Type {http.request.header.content-type}
      header_down Access-Control-Allow-Origin "*"
    }
  }

  reverse_proxy * https://a-luckly-website.com {
    header_up -*
  }
}

```

此文件配置了三个不同的反向代理。第一个反向代理处理路径 /v2ray，将请求转发到本地地址 127.0.0.1:2333。第二个反向代理处理路径 `/your/secret/api/path`，并为此路径设置 CORS 标头，然后将 POST 请求发送到 `https://api.openai.com`。最后一个反向代理将所有其他请求转发到 `https://a-luckly-website.com`，不做任何其他更改。

此 Caddyfile 允许您在访问后端服务时进行一些有用的更改，如添加 CORS 标头并更改 HTTP 标头。

这个配置文件还有一个很好的特性，是可以让您对外分享您的 API 路径，而不必担心泄露您的 API key。此外，该配置文件还允许您为特定 API 路径指定不同的反向代理规则，减少了被主动探测的风险。总的来说，这个 Caddyfile 可以大大提高您的 API 的可用性和安全性。
