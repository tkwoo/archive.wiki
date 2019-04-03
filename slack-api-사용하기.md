1. Web hook

```
import json
import requests
 
def main():
 
    webhook_url = "복사한 url"
    content = "WebHook Test"
    payload = {"text": content}
 
    requests.post(
        webhook_url, data=json.dumps(payload),
        headers={'Content-Type': 'application/json'}
    )
if __name__ == '__main__':
    main()
```

2. slacker bot
https://api.slack.com/docs/message-attachments

```
from slacker import Slacker
 
slack_token = '<token>'
slack = Slacker(slack_token)
dic = {"title": "Slack API Documentation", "color" : "#2eb886" }
 
attachments = [dic]
 
slack.chat.post_message('#channel', 'text', attachments=attachments)
```