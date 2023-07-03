## 反向代理

反向代理是指在服务器端设置软件将 `/v1/chat/completions` 的请求反向代理到`https://api.openai.com/`。通过使用这种方法，可以避免 IP 被 OPENAI 封禁，并且多人共享的情况也可以得到有效解决。

[chatgpt-api-web](https://github.com/heimoshuiyu/chatgpt-api-web) 只是一个网页，不关心后端在哪里。因此，只要指定 key 和 api 端点即可通过反向代理访问 OPENAI。例如可以使用部署在 AWS Lambda 上的后端: [https://heimoshuiyu.github.io/chatgpt-api-web/?key=woshimima&api=https%3A%2F%2F3xewsdvql2bo56by6jdxdlyaca0sdier.lambda-url.us-east-1.on.aws%2F&mode=fetch](https://heimoshuiyu.github.io/chatgpt-api-web/?key=woshimima&api=https%3A%2F%2F3xewsdvql2bo56by6jdxdlyaca0sdier.lambda-url.us-east-1.on.aws%2F&mode=fetch)

## 教程

- [OPENAI API 反向代理教程 - 使用 caddy](https://github.com/heimoshuiyu/chatgpt-api-web/wiki/OPENAI-API-%E5%8F%8D%E5%90%91%E4%BB%A3%E7%90%86%E6%95%99%E7%A8%8B)
- [OPENAI API 反向代理教程 使用 腾讯云函数和 caddy](https://github.com/heimoshuiyu/chatgpt-api-web/wiki/OPENAI-API-%E5%8F%8D%E5%90%91%E4%BB%A3%E7%90%86%E6%95%99%E7%A8%8B-%E4%BD%BF%E7%94%A8-%E8%85%BE%E8%AE%AF%E4%BA%91%E5%87%BD%E6%95%B0%E5%92%8C-caddy)
- [OPENAI API 反向代理教程 使用 AWS Lambda](https://github.com/heimoshuiyu/chatgpt-api-web/wiki/OPENAI-API-%E5%8F%8D%E5%90%91%E4%BB%A3%E7%90%86%E6%95%99%E7%A8%8B-%E4%BD%BF%E7%94%A8-AWS-Lambda)