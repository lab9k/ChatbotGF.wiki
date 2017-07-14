In order to give our users maximal possibilities, we have added a Persistent menu, in the next paragraph you can find the code we used to make the menu. We used an application like Postman to send a POST(only one time) to 

> https://graph.facebook.com/v2.6/me/messenger_profile?access_token=<your_token>

If you want to find out what your token is you can locate it at [My facebook app](https://developers.facebook.com/apps/) after you linked your bot with a certian Facebook page.

> You need to have a *Get Started* button before you can add a menu

## The JSON
```json
{
  "persistent_menu":[
    {
      "locale":"default",
      "composer_input_disabled":false,
      "call_to_actions":[
        {
          "title":"Start",
          "type":"nested",
          "call_to_actions":[
            {
              "title":"In't Gents",
              "type":"postback",
              "payload":"GET_STARTED_PAYLOAD°°GENTS"
            },
            {
              "title":"Nederlands",
              "type":"postback",
              "payload":"GET_STARTED_PAYLOAD°°NL"
            },
             {
              "title":"English",
              "type":"postback",
              "payload":"GET_STARTED_PAYLOAD°°EN"
            }
          ]
        },
        {
          "title":"Info",
          "type":"nested",
          "call_to_actions":[
          	{
	          "type":"web_url",
	          "title":"Website",
	          "url":"https://gentsefeesten.stad.gent/",
	          "webview_height_ratio":"full"
        	},
        	{
	          "type":"web_url",
	          "title":"Privacy Policy",
	          "url":"https://chatbot.lab9k.gent/info.html",
	          "webview_height_ratio":"full"
        	}
    	  ]
    	},
        {
            "title":"Toilet",
            "type":"postback",
            "payload":"GET_USER_LOCATION°true°EN"
        }
	]
    }
    ]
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