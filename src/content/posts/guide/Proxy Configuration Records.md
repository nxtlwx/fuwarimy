---
title: Nginx Reverse Proxy Configuration
published: 2026-12-11
description: "Nginx 统一 443 入口、WebSocket、XHTTP 与 gRPC 反向代理配置及踩坑记录。"
image: "/images/IMG_20261007_102139_073.jpg"
tags: ["自己", "配置", "反向代理", "Nginx"]
category: 配置
draft: false
---
![图片描述](/images/img360643292_1794159699195.jpg)
# Nginx 反向代理配置与实践

因为我的服务器上有多个服务需要使用 HTTPS 443 端口，同时还需要兼容不同的通信协议，因此选择使用 Nginx 作为统一入口。

这篇文章主要记录我在配置过程中尝试过的方案、遇到的问题，以及最终整理出的配置。

整个架构的核心是：

- Nginx 统一监听公网 443 端口。
- 后端服务只监听本地端口，不直接占用公网 443。
- 根据不同的 URL 路径，将请求转发到对应的本地服务。
- 分别处理 HTTP、WebSocket、XHTTP 和 gRPC。

## 第一部分：最初的配置方案

最初的方案希望通过一个 Nginx 服务同时处理 HTTP、WebSocket、XHTTP 和 gRPC。

但是在实际配置中，发现部分指令的上下文位置和协议设置存在问题。

### 1. WebSocket 全局变量

首先需要在 Nginx 的 `http` 配置块中定义 Upgrade 映射：

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}
```

注意：`map` 必须放在 `http` 上下文中，不能放在 `server` 内部。

### 2. 原始配置的问题

原始方案中存在以下问题：

1. `map` 放置位置不正确。
2. HTTP 代理与 gRPC 代理的处理方式没有完全区分。
3. 部分请求头被无条件设置为 WebSocket 升级。
4. 缺少对后端实际协议支持情况的确认。

因此，第一版不建议直接使用。

## 第二部分：实际使用的配置

下面是整理后的配置方案。

此配置以 Nginx 统一监听 443 为基础，使用不同的 URL 路径分发请求。

### 1. 基础配置

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;

    server_name 域名;

    ssl_certificate /etc/letsencrypt/live/域名/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/域名/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_stapling off;

    root /var/www/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

### 2. 管理面板反向代理

管理面板使用独立的本地端口。

```nginx
location ^~ /admin/dashboard {
    client_max_body_size 0;

    proxy_pass http://127.0.0.1:4300;
    proxy_http_version 1.1;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;

    proxy_buffering off;
    proxy_request_buffering off;

    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
}
```

这里保留了 WebSocket 支持，适用于确实需要 WebSocket 的管理面板。

### 3. WebSocket 代理

例如 VMess + WebSocket 或 VLESS + WebSocket。

```nginx
location ^~ /api/clients {
    client_max_body_size 0;

    proxy_pass http://127.0.0.1:4100;
    proxy_http_version 1.1;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;

    proxy_buffering off;
    proxy_request_buffering off;

    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
}
```

WebSocket 需要正确处理 Upgrade 和 Connection 请求头，否则连接可能无法正常升级。

### 4. XHTTP / HTTP 代理

XHTTP 使用 HTTP 代理模块，而不是 gRPC 模块。

```nginx
location ^~ /api/v1/replication/files/archive/ {
    client_max_body_size 0;

    proxy_pass http://127.0.0.1:6100;
    proxy_http_version 1.1;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    proxy_buffering off;
    proxy_request_buffering off;

    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
}
```

这里关闭请求和响应缓冲，主要是为了避免长连接、流式传输过程中产生不必要的缓冲延迟。

如果使用 HTTP/2 作为 Nginx 到后端的代理协议，需要同时确认 Nginx 版本及后端支持情况。

### 5. gRPC 代理

gRPC 需要使用独立的 `grpc_pass` 指令。

```nginx
location ^~ /storage.drive.v1.ChunkUploadService/ {
    client_max_body_size 0;

    grpc_pass grpc://127.0.0.1:6200;

    grpc_set_header Host $host;
    grpc_set_header X-Real-IP $remote_addr;
    grpc_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    grpc_set_header X-Forwarded-Proto $scheme;

    grpc_read_timeout 600s;
    grpc_send_timeout 600s;

    grpc_buffer_size 32k;
}
```

注意：

- gRPC 需要 HTTP/2。
- 使用 `grpc_pass`，不能简单替换成 `proxy_pass`。
- `grpc_buffer_size` 是响应缓冲区大小，不是关闭缓冲的开关。
- gRPC 的错误拦截应根据实际需求配置 `grpc_intercept_errors` 和 `error_page`。

## 第三部分：配置总结

经过这次配置，发现 Nginx 反向代理最重要的不是简单地把端口转发出去，而是正确区分不同协议的工作方式。

| 协议 | Nginx 指令 | 后端示例端口 |
|---|---|---|
| HTTP | proxy_pass | 4300 |
| WebSocket | proxy_pass + Upgrade | 4100 |
| XHTTP | proxy_pass | 6100 |
| gRPC | grpc_pass | 6200 |

以上端口只是本次配置中的示例，实际使用时需要与后端服务的监听端口保持一致。

## 结尾

这篇文章主要记录自己在服务器反向代理配置中的实践过程。

由于服务器上涉及的服务较多，而且部分配置是在与 AI 交流后逐步调整的，因此没有把所有历史配置都整理出来。

后续如果有时间，会继续补充 Nginx 的 HTTP/2、HTTP/3、QUIC，以及不同传输协议之间的组合配置。