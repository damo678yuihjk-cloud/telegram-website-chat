# Telegram + 网站客服

**语言：** [English](README.en.md) | [简体中文](README.zh-CN.md)

一个面向多语言客服场景的公开展示与接入说明仓库，说明如何把网站访客咨询和 Telegram 客户消息接入同一个客服工作台。

![万能客服系统](https://www.vungurud.com/wankefu-icon-2000-content-large.png)

## 展示内容

- 网站客服 Widget 接入
- Telegram 客服接入
- 网站与 Telegram 消息进入同一个坐席工作台
- 多语言实时翻译
- 访客 IP、地区、设备、系统和自定义参数
- 浏览器工作台与 PWA
- 私有化部署规划

## 在线地址

- 中文官网：https://www.vungurud.com/
- 英文官网：https://www.vungurud.com/en/
- 在线演示：https://www.vungurud.com/demo
- 多语言客服：https://www.vungurud.com/features/multilingual-live-chat/
- Telegram 客服：https://www.vungurud.com/integrations/telegram/
- 私有化部署：https://www.vungurud.com/solutions/private-deployment/

## 文档

- [快速接入](docs/quickstart.zh-CN.md)
- [Telegram Bot 配置](docs/telegram-bot.zh-CN.md)
- [私有化部署说明](docs/private-deployment.zh-CN.md)
- [Widget 示例](examples/widget-demo.html)
- [安全策略](SECURITY.zh-CN.md)
- [参与贡献](CONTRIBUTING.zh-CN.md)

## 整体流程

```text
网站访客
   │
   ▼
网站客服 Widget ─────┐
                    ├──► 统一客服工作台 ──► 坐席
Telegram 客户 ───────┘
                    │
                    ▼
             翻译与访客上下文
```

## 仓库范围

本仓库只包含公开文档、接入示例、产品介绍和部署规划。

生产源码、服务器配置、账号密钥、客户数据、签名文件和私有化部署包不会公开到这里。

## 联系

- Telegram：https://t.me/damo886688
- Telegram：https://t.me/gongying8866
- 官网：https://www.vungurud.com/

