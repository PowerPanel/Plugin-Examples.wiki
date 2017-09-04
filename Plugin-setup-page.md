## Setting up your plugin made easy for our customers

To create a new plugin it's always a lot of work. So you are building your plugin to comfort the PowerPanel customer the don't have to develop their self. You also need to make sure your plugin is easy to setup. A lot of users don't understand terms like json, php, xml, rest and so on. So we need to take care not bothering the users with complex settings and a complex plugin setup. Therefor we have created a universal plugin setup system. All plugins interact with different modules in PowerPanel, but the plugin setup is for all plugins the same. You are free to use as many setup parameters you need, but always keep in mind "keep it simple".

Each setup parameter your plugin need, you have to give it a label and a small description. You can use the following input types:
- text (gives a input text box)
- password (gives a password input box, use this alway's for passwords or hashes)
- switch (gives a nice switch, use this for true of false values)
- select (gives a select box, you can supply options also, check somewhere this document for details)

The plugin setup supports also multi language. english (en) is the default. If en is not defined your plugin will be rejected, so make sure you have always English included. All other language you are free to add.

The plugin setup support one images, this can be used for a logo or other related images.

If all the information is added to the plugin setup parameters it will look like the below images.

![](https://github.com/PowerPanel/Plugin-Examples/blob/master/documentation/images/plugin_preview.png)

This image is shown in the PowerPanel marketplace and on our website.

![](https://github.com/PowerPanel/Plugin-Examples/blob/master/documentation/images/plugin_setup_example.png)
This image is the actually setup page the user has to enter the information to use this plugin.

## Okay, how do I create this setup page for my Plugin?
Short awnser: Create 3 json objects bundel on you plugin and your good to go:

**Object 1: Plugin description:**
```
{
  "title": {
    "nl": "Short plugin title",
    "en": "Korte plugin titel",
    "es":""
  },
  "subject": {
    "en": "Something interesting for your plugin",
    "nl": "Iets interessants over jouw plugin",
    "es":""
  },
  "description": {
    "en": "Description about your plugins, what is does and how it can help your customers.",
    "nl": "Omschrijving van je plugin wat het doet en hoe het je klant kan helpen.",
    "es":""
  }
}
``` 

**Object 2: Plugin setup settings:**
```
{
  "address": {
    "label": {
      "en": "Field name / label",
      "nl": "Veld naam / label"
    },
    "type": "text",
    "tooltip": {
      "en": "This is a tooltip showing extra information on the label",
      "nl": "Dit is een tooltip met extra informatie welke getoond wordt bij het label"
    },
    "value": "default value"
  }
}
```

**Object 3: Plugin extra settings:**
In same cases you need extra information to have your plugin working correctly, in this case you can discus the options with our developers. Below there is an example on how to use:
- add a 'function' array, this functions will executed on plugin setup. So if needed the plugin can start after enabling the plugin.
- add server_support object. this need always to have a testConnection function. To make sure customer has enter the correct details in the plugin setup
```
{
  "function": ["getTLDPrices", "retrieveDomains"],
  "server_support": {
    "testConnection": [
      "address",
      "login",
      "hash"
    ]
  }
}
```


























```
{
  "description": {
    "en": "Manage your domains and let your customers manage their domains with this plugin. You and your customers can also order new domainnames at OpenProvider in the integrated webshop of PowerPanel ",
    "nl": "Met deze plugin is het mogelijk om je domeinnamen te beheren via PowerPanel. Ook is het mogelijk om je klanten nieuwe domeinnamen te laten bestellen via de webshop."
  },
  "subject": {
    "en": "Connect your OpenProvider domain account",
    "nl": "Koppel je OpenProvider domein account"
  },
  "title": {
    "nl": "Openprovider domeinnamen",
    "en": "Openprovider Domains"
  }
}
```
