---
title: Nginx reverse proxy configuration
published: 2026-12-11
description: "Detailed configuration for a reverse proxy."
image: "./cover.jpeg"
tags: ["自己", "配置", "反代"]
category: 配置
draft: false
---


```yaml
---
title: My First Blog Post
published: 2026-12-11
description: This is the first post of my new Astro blog.
image: ./cover.jpg
tags: ["自己", "配置", "反代"]
category: Front-end
draft: false
---



![图片描述](/images//workspaces/fuwarimy/src/assets/images/img_289720154_1771904489587.jpg)


# Detailed configuration for a reverse proxy

因为我的服务器需要反代和各种需要443的端口并和ai 交流后的配置。

## 第1部分
HTML文件
---
'''html

map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name 域名;

    ssl_certificate /etc/letsencrypt/live/域名/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/域名/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_stapling off;

    root /var/www/html;
    index gundam_3d_model.html;

    location /sawxg/ {
        proxy_pass http://127.0.0.1:4001;  #反代的端口
        proxy_http_version 1.1;

        # 传递真实客户端 IP 与协议头
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # 支持 WebSocket 连接（如后台面板、实时日志等）
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }

    #-----------------------------WebSocket------------------# 
    location /api/v1/replication/status/sync-stream/ {
        proxy_pass http://127.0.0.1:6000;


        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;


        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;


        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }
   #-----------------------------------------XHTTP----------------------------------#
    location /api/v1/replication/files/archive/ {
    proxy_pass http://127.0.0.1:6100;

    proxy_http_version 2;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    proxy_buffering off;
    proxy_request_buffering off;

    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
    }
      #-----------------------------------------GRPC----------------------------------#
    location /storage.drive.v1.ChunkUploadService/ {

        grpc_pass grpc://127.0.0.1:6200; 
        grpc_set_header Host $host;
        grpc_set_header X-Real-IP $remote_addr;
        grpc_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        grpc_set_header X-Forwarded-Proto $scheme;
        grpc_read_timeout 600s;
        grpc_send_timeout 600s;
        grpc_buffering off;
    }
}


'''
---

上述的版本有问题架构上是没有的。

## 第2部分
这个版本能用的情况。
---
'''html

server {
    listen 443 ssl ;
    listen [::]:443 ssl ;
    
    server_name 域名;

    ssl_certificate /etc/letsencrypt/live/域名/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/域名/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_stapling off;

    root /var/www/html;
    index index.html;

    location / {
       
    }
    location ^~ /admin/dashboard {
        client_max_body_size 0;
        proxy_http_version 1.1;
        
        # 严格透传 Header
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        
        # XHTTP/WebSocket 必须的协议升级
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        
        # 禁用缓存，保证流式传输流畅
        proxy_request_buffering off;
        proxy_buffering off;

        # 核心：拦截后端错误，防止后端暴露 400/500 等特征
        proxy_intercept_errors on;

        # 转发到本地后端
        proxy_pass http://127.0.0.1:4300;     



    }
	# ==========================================
    # 1. 扩展：WebSocket 节点 (例如 vmess+ws / vless+ws)
    # ==========================================
    location ^~ /api/clients {
        client_max_body_size 0;
        proxy_http_version 1.1;
        
        # 核心：WebSocket 必须的协议升级头部
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        
        # 禁用缓存，保证实时流传输
        proxy_buffering off;
        proxy_request_buffering off;
        proxy_intercept_errors on;

        # 转发到你本地的 WebSocket 后端端口（例如 4431）
        proxy_pass http://127.0.0.1:4100; 
    }

    # ==========================================
    # 2. 扩展：gRPC 节点 (例如 vless+gRPC)
    # ==========================================
    location ^~ /api/records/ping {
        client_max_body_size 0;
        
        # 核心：gRPC 必须使用 grpc_pass，并且走 grpc:// 协议
        grpc_pass grpc://127.0.0.1:4200; # 你本地的 gRPC 后端端口（例如 4432）
        
        # gRPC 专属错误拦截与控制头
        grpc_set_header Host $host;
        grpc_set_header X-Real-IP $remote_addr;
        grpc_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        
        # 缓存控制
        grpc_buffer_size 32k;
        grpc_intercept_errors on;
    }
}
---
'''

## 第3部分

emm 写到这里结束了，实在是不想在ssh上服务器扒配置了，就到这里结束。


## 结尾






















