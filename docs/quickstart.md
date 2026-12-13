# Quick Start

**Language:** [English](quickstart.md) | [简体中文](quickstart.zh-CN.md)

This guide describes the public integration flow for a website chat and Telegram support workspace.

## 1. Create a support space

Register or sign in at:

https://www.vungurud.com/register

After sign-in, open the setup page:

https://www.vungurud.com/console/settings

## 2. Copy the website widget

Look for the website integration section and copy the generated script.

Place it before the closing `</body>` tag:

```html
<script
  src="https://www.vungurud.com/widget.js"
  data-key="YOUR_PUBLIC_WIDGET_KEY"
  async
></script>
```

Do not publish a real access key in this public repository.

## 3. Test website chat

Open your website in a browser and start a test conversation.

Confirm:

- The chat launcher appears.
- The visitor message reaches the agent workspace.
- The agent can reply.
- Translation appears when configured.

## 4. Connect Telegram

See [Telegram bot setup](telegram-bot.md).

## 5. Go online

Sign in to the agent workspace, switch to online status, and take the test conversation.

Agent workspace:

https://www.vungurud.com/console/workbench

