
In order to give our users maximal possibilities, we have added a Persistent menu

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