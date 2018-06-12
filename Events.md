Angelia provides an event API to let you react to your surrounding and whatever is happening. You simply create an event listener for an event of your choice and Angelia will automatically notify your listener when the event happens.

For example this eventhandler will print out any chat messages you receive to STDOUT.:
```
public class ExampleHandler implements AngeliaListener {

	@AngeliaEventHandler
	public void handleChat(ChatMessageReceivedEvent e) {
		System.out.println(e.getMessage());
	}
}
```

When creating an event listener, the class containing the event handling method must implement [AngeliaListener](https://github.com/Maxopoly/Angelia-core/blob/master/src/main/java/com/github/maxopoly/angeliacore/event/AngeliaListener.java). Additionally the listener method must be annotated with `@AngeliaEventHandler`. To start listening with an instance of an AngeliaListener you have to register it in an EventHandler. Each EventHandler is bound to an instance of a server connection and will handle events created by this connection. So to register you listener, you'd usually do something like:

`serverConnection.getEventHandler().registerListener(listenerInstance);`

The same way you can also unregister a listener to keep it from receiving further broadcasts:


`serverConnection.getEventHandler().unregisterListener(listenerInstance);`

For more information on how this works look at the implementation [here](https://github.com/Maxopoly/Angelia-core/blob/master/src/main/java/com/github/maxopoly/angeliacore/event/EventBroadcaster.java)

For a full list of currently supported events see [here](https://github.com/Maxopoly/Angelia-core/tree/master/src/main/java/com/github/maxopoly/angeliacore/event/events). If you need an event that currently does not exist, feel free to make a pull request to add it.