
In order to give our users maximal possibilities, we have added a Persistent menu, in the next paragraph you can find the code we have used to make the menu. We used an application like Postman to send a POST to 

> https://graph.facebook.com/v2.6/me/messenger_profile?access_token=<your_token>

## The menu in JSON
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