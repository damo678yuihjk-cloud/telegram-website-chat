# Telegram Bot Setup

**Language:** [English](telegram-bot.md) | [简体中文](telegram-bot.zh-CN.md)

Telegram support connects customer conversations with a shared agent workspace.

## 1. Create a bot

Open Telegram and contact the official bot account:

```text
@BotFather
```

Run:

```text
/newbot
```

Choose a display name and username, then keep the generated token private.

## 2. Configure the workspace

Sign in to the setup page:

https://www.vungurud.com/console/settings

Find the Telegram integration section and enter the bot token.

Save the configuration and confirm the bot is bound to the intended tenant.

## 3. Test the message flow

1. Open the bot from a separate Telegram account.
2. Send a test message.
3. Confirm the message appears in the agent workspace.
4. Reply from the workspace.
5. Confirm the reply reaches Telegram.

## 4. Translation

Enable tenant translation settings if the Telegram customer and agent use different languages.

Confirm:

- Original message is retained.
- Translated text is displayed.
- Agent replies are translated back when configured.

## Security

- Never commit the Telegram bot token.
- Revoke a leaked token through BotFather immediately.
- Do not post customer chat screenshots without removing personal data.

