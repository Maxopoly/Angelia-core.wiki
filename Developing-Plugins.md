Angelia offers a botting API, which lets you develop complex bots to achieve levels of automations that are impossible with applications like MacroMod. 

## How do I make a bot?

First of all Bots are java classes, which extend [AngeliaPlugin](https://github.com/Maxopoly/Angelia-core/blob/master/src/main/java/com/github/maxopoly/angeliacore/plugin/AngeliaPlugin.java). For information on what the individual methods do and when they are called, see the javadoc of AngeliaPlugin. You'll likely want to use [Maven](https://maven.apache.org/) to automate dependencies and the build process, an example dummy plugin doing so can be found [here](https://github.com/maxopoly/angelia-plugin-dummy). Feel free to copy from this dummy.


## How do I get my bot into a running Angelia instance?

Bots are provided to the Angelia JVM in the form of separate jars. These jars should reside in a folder called `/plugins` relative to the execution path. Plugins jars are loaded using [Javas ServiceLoader API](https://docs.oracle.com/javase/7/docs/api/java/util/ServiceLoader.html). This means you will need to create a META-INF entry for each of your bot classes, the easiest way to do so is using [Kohsukes metainf-services](https://github.com/kohsuke/metainf-services). Add it as dependency and then all you have to do is adding `@MetaInfServices(AngeliaPlugin.class)` as annotation before your bot class. Plugins are automatically loaded by Angelia on startup and can be reloaded dynamically. A single jar may contain multiple bots. 

If you did not understand this section, just copy what is done in the [plugin-dummy](https://github.com/maxopoly/angelia-plugin-dummy).


## How do I run my bot?

This depends on the execution wrapper you are using. If you are using Angelia-cmd, you'll want to run `runplugin pluginName`.
