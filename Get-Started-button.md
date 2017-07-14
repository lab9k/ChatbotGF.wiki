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

The **persistent menu** is a list, we only have one element(locale), our locale is default but if you want to make it [I18n](https://en.wikipedia.org/wiki/Internationalization_and_localization)you can make a ``` "locale": "en_US" ``` with of course the extra information.
Each **locale** have a *call_to_actions* list which contains the buttons, if you want the specific information I would recommend you to visit [Facebook Persistent Menu](https://developers.facebook.com/docs/messenger-platform/messenger-profile/persistent-menu).

### Buttons

* Url buttons that refer to website(like our policy)
* Nested buttons that opens a new window with more buttons
* Payload buttons that send us message so we can handle them

We have opted to make our bot [I18n](https://en.wikipedia.org/wiki/Internationalization_and_localization) (without storing any persistent data of the users) so we though to add the language in the payload, [PayloadData](https://github.com/lab9k/ChatbotGF/blob/master/ChatbotGF/Backend%20Chatbot%20Gentse%20Feesten/BotData/PayloadData.cs) is a class that convert this payload in a list of string, the first element is to define which method get called, the second is a value for a message or a bool like we did at toilet, third is the language(we have Dutch, English and Ghents it's a locale dialect)