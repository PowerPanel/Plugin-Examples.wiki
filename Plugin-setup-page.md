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
this image is the actually setup page the user has to enter the information to use this plugin.

