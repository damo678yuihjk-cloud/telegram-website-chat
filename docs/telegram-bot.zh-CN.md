# Telegram Bot 配置

**语言：** [English](telegram-bot.md) | [简体中文](telegram-bot.zh-CN.md)

Telegram 客服用于把客户私聊消息接入统一坐席工作台。

## 1. 创建 Bot

在 Telegram 中联系：

```text
@BotFather
```

发送：

```text
/newbot
```

按提示设置名称和用户名，保存生成的 Token。不要在公开仓库、截图或日志中暴露 Token。

## 2. 配置工作台

登录：

https://www.vungurud.com/console/settings

找到 Telegram 接入配置，填入 Bot Token，并确认绑定到正确租户。

## 3. 测试消息

1. 用另一个 Telegram 账号打开 Bot。
2. 发送测试消息。
3. 确认消息进入坐席工作台。
4. 从工作台回复。
5. 确认回复到达 Telegram。

## 4. 测试翻译

如果客户和坐席使用不同语言，开启租户翻译配置并确认：

- 保留原文
- 显示译文
- 坐席回复可翻译回客户语言

## 安全

- 不要提交 Bot Token
- Token 泄露后立即在 BotFather 中撤销
- 截图前删除客户隐私数据

