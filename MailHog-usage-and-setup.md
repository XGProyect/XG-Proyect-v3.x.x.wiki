[MailHog](https://github.com/mailhog/MailHog) is a convenient tool to intercept email traffic and see emails locally.

## Setup
Once your game is installed:

1. Go to your game admin panel
2. Go to "Server Configuration" > "Mail settings"
3. Choose from the left dropdown list, under protocol, SMTP.
4. On the right, choose as host: mailhog, and port: 1025
5. Save your settings.

And that's it! Any email that the server sends will be received at http://localhost:8025/