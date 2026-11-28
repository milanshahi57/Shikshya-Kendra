# Environment Setup

1. Create a `.env` file in the project root (same folder as `manage.py`).
2. Add your settings:

```env
SECRET_KEY=your_secret_key_here
DEBUG=True
EMAIL_HOST_USER=yourgmail@gmail.com
EMAIL_HOST_PASSWORD=your_app_password_here
DEFAULT_FROM_EMAIL=yourgmail@gmail.com
```

3. Restart the Django server.

## Gmail App Password
1. Go to [Google Account Security](https://myaccount.google.com/security).
2. Enable 2-Step Verification.
3. Open "App passwords" and generate one for "Mail".
4. Use the 16-character password in `.env`.

## Security
- `.env` is ignored by Git and never committed.
- Use an app password, not your real Gmail password.