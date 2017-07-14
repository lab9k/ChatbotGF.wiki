If you want to make your images in a Generic template click able(DefaultAction) you have to make sure your domains are white listed.

> If you use several difference domains you have to whitelist each one of them. If you don't Facebook wont send the message
>> Whitelisting (in our case) [Gentse Feesten](https://gentsefeesten.stad.gent) is enough to get everything from that domains([like](https://gentsefeesten.stad.gent/nl/day/17/category))

Everything from here on is analog to [Persistent menu](https://github.com/lab9k/ChatbotGF/wiki/Persistent-menu) and [Get Started button](https://github.com/lab9k/ChatbotGF/wiki/Get-Started-button)

## The JSON 
```json
{
  "setting_type" : "domain_whitelisting",
  "whitelisted_domains" : ["https://gentsefeesten.stad.gent"],
  "domain_action_type": "add"
} 
```

## JSON file explained

You have to specifies the type, else Facebook don't know what to do, of course you have to say what the domain is and the type(add or remove) more at [Whitelisting Domain](https://developers.facebook.com/docs/messenger-platform/thread-settings/domain-whitelisting)

