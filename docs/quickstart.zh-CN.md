# 快速接入

**语言：** [English](quickstart.md) | [简体中文](quickstart.zh-CN.md)

本文说明如何把网站客服和 Telegram 客服接入统一工作台。

## 1. 创建客服空间

注册或登录：

https://www.vungurud.com/register

登录后打开接入配置：

https://www.vungurud.com/console/settings

## 2. 复制网站 Widget

在接入配置中找到网站接入，复制生成的脚本。

放到网站 `</body>` 前：

```html
<script
  src="https://www.vungurud.com/widget.js"
  data-key="YOUR_PUBLIC_WIDGET_KEY"
  async
></script>
```

不要把真实 Key 提交到公开仓库。

## 3. 测试网站客服

用浏览器打开网站并发送测试消息，确认：

- 客服入口正常显示
- 访客消息进入坐席工作台
- 坐席可以回复
- 配置翻译后能显示译文

## 4. 接入 Telegram

参考：

[Telegram Bot 配置](telegram-bot.zh-CN.md)

## 5. 上线接待

登录工作台并切换为在线接待：

https://www.vungurud.com/console/workbench

