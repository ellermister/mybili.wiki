如果你的网络无法直接访问 api.telegram.org，可以通过以下方式解决。在 Mybili 系统设置 中，你可以自定义 Telegram Bot API 域名。

>  ✅ 记得填写完整的 HTTPS 地址，例如：  
> https://api.telegram.org

<hr>

## 🔁 方案一：使用自己的服务器进行反向代理（推荐）

准备一台可访问外网的服务器。

在服务器上配置反向代理，将你的域名指向 api.telegram.org。

在 Mybili 设置中填入你自己的 API 域名，例如：

> https://tg-api.yourdomain.com


### 🛠 Nginx 反向代理示例（HTTPS）

```nginx
server {
    listen 443 ssl;
    server_name tg-api.yourdomain.com;

    # 你的 SSL 证书路径（Let's Encrypt 或其他证书均可）
    ssl_certificate /etc/nginx/ssl/yourdomain/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/yourdomain/privkey.pem;

    # 推荐加上 HTTP/2（可选）
    listen 443 ssl http2;

    location / {
        proxy_pass https://api.telegram.org;
        
        # 保持客户端请求头信息
        proxy_set_header Host api.telegram.org;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;

        # 超时设置（防止偶尔长时间请求失败）
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }
}

# 可选：HTTP 自动跳转到 HTTPS
server {
    listen 80;
    server_name tg-api.yourdomain.com;
    return 301 https://$host$request_uri;
}

```


> 优点：稳定、可控，适合长期使用。

## ☁️ 方案二：使用 Cloudflare Workers 免费代理（无服务器方案）

如果你没有服务器，可以使用 Cloudflare Workers 来实现免费反代。

1. 在 Cloudflare 创建一个 Worker。

2. 绑定自己的域名（不绑定的话，Cloudflare 的子域可能仍然被阻断）。

3. 填入以下代码作为 worker.js：

```js
addEventListener('fetch', event => {
  event.respondWith(handleRequest(event.request))
})

const tg_host = "api.telegram.org";

async function handleRequest(request) {
  const u = new URL(request.url);
  u.host = tg_host;
  // 保留原始路径
  u.pathname = u.pathname;

  const req = new Request(u, {
    method: request.method,
    headers: request.headers,
    body: request.body
  });

  return fetch(req);
}
```

> 优点：完全免费、部署简单  
> 注意：必须使用自己的自定义域名来绑定 Worker，才能保证连接成功率。