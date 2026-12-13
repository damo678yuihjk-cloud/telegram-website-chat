# Private Deployment Planning

**Language:** [English](private-deployment.md) | [简体中文](private-deployment.zh-CN.md)

Private deployment is intended for teams that need control over domains, databases, media storage, and security settings.

## Planning checklist

- Domain and HTTPS certificate
- Application server
- Database
- Redis or cache service if required
- Media or object storage
- SMTP mail service
- Backups
- Monitoring and alerts
- Log retention
- Access control

## Deployment outline

1. Prepare servers and DNS.
2. Enable HTTPS.
3. Create the database.
4. Configure environment variables.
5. Build and deploy the frontend.
6. Start the backend service.
7. Configure Nginx or OpenResty.
8. Verify HTTP API and WebSocket connectivity.
9. Test registration, chat, Telegram, translation, and media upload.
10. Configure backup and monitoring.

## Public website

https://www.vungurud.com/solutions/private-deployment/

## Contact

https://t.me/damo886688

https://t.me/gongying8866

