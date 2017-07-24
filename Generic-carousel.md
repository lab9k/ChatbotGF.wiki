#Generic carousel

Whenever we give the user a list of events we use this format. A carousel with multiple "cards". Each card is build [the same way](https://github.com/lab9k/ChatbotGF/blob/master/ChatbotGF/Backend%20Chatbot%20Gentse%20Feesten/MessageBuilder/Factories/CarouselFactory.cs). I will tell you more about the structure, from top to bottom.

## Top to bottom

If an event has an own image we use it, if not we use a [default one](https://github.com/lab9k/ChatbotGF/blob/master/ChatbotGF/Backend%20Chatbot%20Gentse%20Feesten/wwwroot/images/default0.PNG). Next is the option to click on that image there for we used a [whitelisted](https://github.com/lab9k/ChatbotGF/wiki/Domain-Whitelisting) search link
The text in bold is the title of the event, of course every event has a name so that's all we need to do. Underneath the title you have the "subtitle" we use is as basic information, each part of the information is separated by a vertical line. As information we have location, time, free or not and wheelchair friendly. Beneath this you have a link(this is filled in by Facebook and is the domain we whitelisted)

Now you can see the 3 button
> What's it?
Return a little information about the event.
> After this event?
Give you a new list of events but the location is now the same as the location from your pressed card, the hour is from the start of this till the end of time, limited to 3.
> Share
A build in option by Facebook that enable to share the card with friends and family through messenger.


