# Location

After you have chosen the option **A Location** the bot will return you another list to choose from. Which options are **Choose from list** and **Pick a location on the map**. Want to know the button text in Dutch? Feel free to visit [Messages](https://github.com/lab9k/ChatbotGF/blob/master/ChatbotGF/Backend%20Chatbot%20Gentse%20Feesten/messages.json)

## Choose from list

After you pressed this button you will get a list with every "big square". Of course there are more squares then the maximum amount of quick replies so we have added a button **More** which return you another list we also added a **Previous** in case you want to go back to the others.
Every button does almost the same thing, again the bot has two options to answer, found [nothing](https://github.com/lab9k/ChatbotGF/wiki/Suggestions) or [list of events](https://github.com/lab9k/ChatbotGF/wiki/Generic-carousel).

## Pick a location on the map 

You have chosen to mark your location or a random location, of course we are not allowed to use your location without your permission, that why we return a [button](https://developers.facebook.com/docs/messenger-platform/send-api-reference/quick-replies) which is totally made by Facebook. It returns a map where you can pin the position you want. After this you get a short list with 3 "squares" this is the same effect you have in [Choose from list](https://github.com/lab9k/ChatbotGF/wiki/Location#Choose-from-list).