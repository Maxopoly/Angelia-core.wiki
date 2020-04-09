Angelia offers a botting API, which lets you develop complex plugins to achieve levels of automations that are impossible with applications like MacroMod. 

## Coding a plugin

A plugin is a java class, which extends [AngeliaPlugin](https://github.com/Maxopoly/Angelia-core/blob/master/src/main/java/com/github/maxopoly/angeliacore/plugin/AngeliaPlugin.java) and has the [AngeliaLoad](https://github.com/Maxopoly/Angelia-core/blob/master/src/main/java/com/github/maxopoly/angeliacore/plugin/AngeliaLoad.java) annotation. [Here](https://github.com/Maxopoly/Angelia-plugin-dummy/blob/master/src/main/java/com/github/maxopoly/angelia_plugin_dummy/ExampleBot.java) is a complete example of what a plugin needs to have.

You must specify both a unique name and a version for your plugin in the annotation. Optionally you may also specify a description, like this: `@AngeliaLoad(name = "ExampleBot", version = "1.0", description = "Does absolutely nothing!")`

Your plugin class may not have a constructor, instead any setup should be done in the overriden `start()` method

See also the Javadoc of [AngeliaPlugin](https://maxopoly.github.io/Angelia-core/com/github/maxopoly/angeliacore/plugin/AngeliaPlugin.html) for more information

For information on what the individual methods do and when they are called, see the javadoc of AngeliaPlugin. You'll likely want to use [Maven](https://maven.apache.org/) to automate dependencies and the build process, an example dummy plugin doing so can be found [here](https://github.com/maxopoly/angelia-plugin-dummy). Feel free to copy from this dummy.


## Building a plugin

You'll likely want to use [Maven](https://maven.apache.org/) to automate dependencies and the build process, an example dummy plugin doing so can be found [here](https://github.com/maxopoly/angelia-plugin-dummy). Feel free to copy from this dummy, you can build it using `mvn clean package`. If you have no idea what Maven is, a modern IDE can likely automate the build process entirely for you, just google for an appropriate guide. The end result should be a jar of your plugin.


## Loading a plugin

Plugins are provided in the form of separate jars. These jars should reside in a folder called `/plugins` relative to the execution path. A single jar may contain multiple plugins. Plugins are automatically loaded by Angelia upon startup.


## Starting a plugin

This depends on the execution wrapper you are using. If you are using Angelia-cmd, you'll want to run `runplugin pluginName`.


## Supplying startup arguments to a plugin

Assuming you are using angelia-cmd you can add arguments with this syntax:
`runplugin examplebot x=5 z=3 location="0 64 0"`

Quotation marks `"` can be used to quote and include spaces or a back slash `\` can be used to escape, for example:
`runplugin examplebot x=5 z=3 location=0\ 64\ 0`
`runplugin examplebot quoteString="\"quoted text even including a backslash \\ in it\""
