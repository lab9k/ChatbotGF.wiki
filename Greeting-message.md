It is always nice to see a message or a description before you start with the bot, in this case we made a Greeting message for the user, everything from here on is analog to [Persistent menu](https://github.com/lab9k/ChatbotGF/wiki/Persistent-menu) and [Get Started button](https://github.com/lab9k/ChatbotGF/wiki/Get-Started-button)

## The JSON 
```json
{
  "greeting":[
    {
      "locale":"default",
      "text":"De gids voor de Gentse Feesten"
    }, {
      "locale":"en_US",
      "text":"The guide for the Gentse Feesten"
    }
  ] 
}
```

## JSON file explained

The **persistent menu** is a list, we only have one element(locale), our locale is default but if you want to make it [I18n](https://en.wikipedia.org/wiki/Internationalization_and_localization) you can make a ``` "locale": "en_US" ``` with of course the extra information.
Each **locale** have a *call_to_actions* list which contains the buttons, if you want the specific information I would recommend you to visit [Facebook Persistent Menu](https://developers.facebook.com/docs/messenger-platform/messenger-profile/persistent-menu).

### Buttons

* Url buttons that refer to website(like our policy)
* Nested buttons that opens a new window with more buttons
* Payload buttons that send us message so we can handle them

We have opted to make our bot [I18n](https://en.wikipedia.org/wiki/Internationalization_and_localization) (without storing any persistent data of the users) so we though to add the language in the payload, [PayloadData](https://github.com/lab9k/ChatbotGF/blob/master/ChatbotGF/Backend%20Chatbot%20Gentse%20Feesten/BotData/PayloadData.cs) is a class that convert this payload in a list of string, the first element is to define which method get called, the second is a value for a message or a bool like we did at toilet, third is the language(we have Dutch, English and Ghents it's a locale dialect)


