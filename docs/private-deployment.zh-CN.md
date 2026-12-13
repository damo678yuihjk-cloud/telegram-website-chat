# 私有化部署说明

**语言：** [English](private-deployment.md) | [简体中文](private-deployment.zh-CN.md)

私有化部署适合需要控制域名、数据库、媒体存储和安全配置的团队。

## 规划清单

- 域名和 HTTPS 证书
- 应用服务器
- 数据库
- Redis 或缓存服务
- 媒体或对象存储
- SMTP 邮件服务
- 备份
- 监控和告警
- 日志保留
- 访问控制

## 部署流程

1. 准备服务器和 DNS。
2. 配置 HTTPS。
3. 创建数据库。
4. 配置环境变量。
5. 构建并部署前端。
6. 启动后端服务。
7. 配置 Nginx 或 OpenResty。
8. 验证 HTTP API 与 WebSocket。
9. 测试注册、聊天、Telegram、翻译和媒体上传。
10. 配置备份和监控。

## 官网

https://www.vungurud.com/solutions/private-deployment/

## 联系

https://t.me/damo886688

https://t.me/gongying8866

