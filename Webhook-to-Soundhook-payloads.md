## Webhook to SoundHook payloads

### iOS App

POST URL
`https://tg-soundhook.herokuapp.com/hook/youtube`

PAYLOAD

```
{
	"user_name"	: <User name>,
	"text"	: <Youtube link>
}
```

### Slack

POST URL
`TBD`

PAYLOAD

```
{
	"user_name"	: <User name>,
	"text"		: <Youtube link>
}
```

EXPECTS (To reply to user)

```
{
	"text": "It's 80 degrees right now.",
	"attachments": [
	    {
	        "text":"Partly cloudy today and tomorrow"
	    }
	]
}
```

### Github

POST URL
`TBD`

PAYLOAD

```
{
    "commits" : [
        {
            "message": "Update README.md",
            "timestamp": "2015-05-05T19:40:15-04:00",
            "url": "https://github.com/baxterthehacker/public-repo/commit/0d1a26e67d8f5eaf1f6ba5c57fc3c7d91ac0fd1c",
            "author": {
            "name": "baxterthehacker",
                "email": "baxterthehacker@users.noreply.github.com",
                "username": "baxterthehacker"
           },
           "committer": {
                "name": "baxterthehacker",
                "email": "baxterthehacker@users.noreply.github.com",
                "username": "baxterthehacker"
             }
        },
        {
            "message": "Update README.md",
            "timestamp": "2015-05-05T19:40:15-04:00",
            "url": "https://github.com/baxterthehacker/public-repo/commit/0d1a26e67d8f5eaf1f6ba5c57fc3c7d91ac0fd1c",
            "author": {
            "name": "baxterthehacker",
                "email": "baxterthehacker@users.noreply.github.com",
                "username": "baxterthehacker"
           },
           "committer": {
                "name": "baxterthehacker",
                "email": "baxterthehacker@users.noreply.github.com",
                "username": "baxterthehacker"
             }
        } ,
        {
            "message": "Update README.md",
            "timestamp": "2015-05-05T19:40:15-04:00",
            "url": "https://github.com/baxterthehacker/public-repo/commit/0d1a26e67d8f5eaf1f6ba5c57fc3c7d91ac0fd1c",
            "author": {
            "name": "baxterthehacker",
                "email": "baxterthehacker@users.noreply.github.com",
                "username": "baxterthehacker"
           },
           "committer": {
                "name": "baxterthehacker",
                "email": "baxterthehacker@users.noreply.github.com",
                "username": "baxterthehacker"
             }
        } ,
        {
            "message": "Update README.md",
            "timestamp": "2015-05-05T19:40:15-04:00",
            "url": "https://github.com/baxterthehacker/public-repo/commit/0d1a26e67d8f5eaf1f6ba5c57fc3c7d91ac0fd1c",
            "author": {
            "name": "baxterthehacker",
                "email": "baxterthehacker@users.noreply.github.com",
                "username": "baxterthehacker"
           },
           "committer": {
                "name": "baxterthehacker",
                "email": "baxterthehacker@users.noreply.github.com",
                "username": "baxterthehacker"
             }
        } 
    ],
    "repository": {
        "name": "public-repo"
    },
    "pusher": {
        "name": "baxterthehacker",
        "email": "baxterthehacker@users.noreply.github.com"
        },
   "sender": {
    "login": "baxterthehacker",
        "avatar_url": "https://avatars.githubusercontent.com/u/6752317?v=3"
    }
}
```

### Zuora

POST URL
`TBD`

PAYLOAD

```xml
<?xml version="1.0" encoding="UTF-8"?><callout>
<parameter name="account_id">11111111</parameter>
<parameter name="SoldToContactCountry">Afghanistan</parameter>
<parameter name="PaymentMethodCity"></parameter>
<parameter name="PaymentCurrency"></parameter>
<parameter name="PaymentAmount">$10.00</parameter>
<parameter name="timestamp">2016-10-06T05:44:14.564-0700</parameter>
</callout>
```