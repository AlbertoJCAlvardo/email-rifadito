# Cool Notifications 📧

A Python library for sending stylish email notifications with cool themes! Currently featuring Matrix and Joker themes, with more to come.

## Features 🌟

- Multiple eye-catching email themes
- Easy to use interface
- Customizable templates
- Support for HTML content
- Error handling and logging
- No external dependencies

## Installation 🔧

```bash
pip install cool-notifications
```

Or install from source:

```bash
git clone https://github.com/yourusername/cool-notifications.git
cd cool-notifications
pip install -e .
```

## Quick Start 🚀

```python
from cool_notifications import NotificationService

# Configure your email settings
settings = {
    'smtp_server': 'smtp.gmail.com',
    'smtp_port': 587,
    'sender_email': 'your-email@gmail.com',
    'sender_password': 'your-app-password',
    'default_target_email': 'recipient@example.com',
    'static_folder': '/path/to/static/files'  # Optional, for theme assets
}

# Create notification service with Matrix theme (default)
notifier = NotificationService(settings, theme='matrix')

# Send a success notification
notifier.send_success_notification(
    message="Operation completed successfully!",
    details={
        "items_processed": 100,
        "success_rate": "98%",
        "duration": "5 minutes"
    }
)

# Send an error notification
notifier.send_error_notification(
    error_message="Database connection failed",
    context_info="Attempting to process daily backup"
)
```

## Available Themes 🎨

### Matrix Theme
- Green-on-black terminal style
- Animated binary rain effect
- Glitch animations
- Perfect for system notifications

### Joker Theme
- Green and purple color scheme
- Animated elements
- Random Joker quotes
- Great for fun notifications

## Theme Screenshots 📸

[Add theme screenshots here]

## Custom Static Files 📁

For themes that use static files (like the Joker theme which can use a custom image):

1. Create a static folder in your project
2. Add the required files (e.g., `joker.png` for Joker theme)
3. Pass the folder path in settings:
```python
settings = {
    # ... other settings ...
    'static_folder': '/path/to/static/files'
}
```

## Configuration ⚙️

All settings are passed as a dictionary when initializing the NotificationService:

| Setting | Description | Default |
|---------|-------------|---------|
| smtp_server | SMTP server address | smtp.gmail.com |
| smtp_port | SMTP port | 587 |
| sender_email | Email address to send from | Required |
| sender_password | Email password or app password | Required |
| default_target_email | Default recipient email | Required |
| static_folder | Path to static files | Optional |

## Using with Gmail 📧

To use with Gmail:

1. Enable 2-factor authentication
2. Generate an App Password:
   - Go to Google Account settings
   - Security > App Passwords
   - Generate new app password
3. Use this app password in your settings

## Contributing 🤝

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a new branch
3. Make your changes
4. Submit a pull request

## License 📄

This project is licensed under the MIT License - see the LICENSE file for details.

## Support 💬

If you have any questions or run into issues, please open an issue on GitHub.# email-rifadito
# email-rifadito
# email-rifadito
# email-rifadito
