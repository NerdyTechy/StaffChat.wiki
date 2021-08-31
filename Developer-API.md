To make use of the Developer API, simply add the jar file as a dependency (Yes, it's the same one as you use on your server) and create a new event listener, the same way you would with any other Spigot event.

The import you will need is: `import me.nerdytechy.staffchat.api.*;`


The events available to use are:
* `StaffChatMessageSent`
* `AdminChatMessageSent`
* `DeveloperChatMessageSent`
* `BuildChatMessageSent`

All events are cancellable.

## Listener Example
```java
@EventHandler
public static void onStaffChatMessage(StaffChatMessageSent e){
  String msg = e.getMessage();
  CommandSender sender = e.getSender();
  
  sender.sendMessage("You just sent a staff chat!");
}
```
This code will trigger whenever someone sends a message in the Staff chat channel.

## Canceller Example
```java
@EventHandler
public static void onDevChatMessage(DeveloperChatMessageSent e){
  e.setCancelled(true);
  e.getSender().sendMessage("Your developer chat message was cancelled");
}
```
This code will cancel every message sent in the Developer chat channel.
