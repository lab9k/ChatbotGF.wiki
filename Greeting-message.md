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

**Greeting message** is yet another list with locales and extra information(in this case text). Luckily Facebook do the most work for us, all they need is a list and they convert it to an amazing site.