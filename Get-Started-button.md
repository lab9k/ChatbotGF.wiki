Most of the time when people start a new conversation they don't know what to say, so we have decided to add a start button. Because of the button the people don't have to know about the bot(and don't have "to start" the conversation), in the next paragraph you can find the code we used to set up the start button. We used an application like Postman to send a POST(only one time) to 

> https://graph.facebook.com/v2.6/me/messenger_profile?access_token=<your_token>

If you want to find out what your token is you can locate it at [My facebook app](https://developers.facebook.com/apps/) after you linked your bot with a certian Facebook page.

## The JSON
```json
{ 
  "get_started":{
    "payload":"GET_STARTED_PAYLOAD"
  }
}
```

## JSON file explained

It looks simple and it is, all you do is "telling" Facebook to make a Get Started Button on your Facebook page and if someone press that button we get a payload(you can choose your own payload, for more [Postback](https://developers.facebook.com/docs/messenger-platform/webhook-reference/postback)
> GET_STARTED_PAYLOAD 