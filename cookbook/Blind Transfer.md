

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/transfer-blind/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
//Bind transfer
BlindTransferTurn blindTransferTurn = new BlindTransferTurn("blind-transfer", "sip:test@example.com");
VoiceXmlInputTurn inputTurn = DialogueUtils.doTurn(context, blindTransferTurn);

if (VoiceXmlEvent.hasEvent(VoiceXmlEvent.CONNECTION_DISCONNECT_TRANSFER, inputTurn.getEvents())) {
    context.getLogger().info("Transfer done");
} else {
    context.getLogger().info("Something went wrong with the transfer.");
}
```



---------------------------

#### Running this example
You can [download](https://github.com/nuecho/rivr-cookbook/archive/transfer-blind.zip) or [browse](https://github.com/nuecho/rivr-cookbook/tree/transfer-blind) the complete code for this example at GitHub.This is a complete working application that you can build and run for yourself.

You can also clone the Rivr Cookbook repository and checkout this example:

`git clone -b transfer-blind git@github.com:nuecho/rivr-cookbook.git`

Then, to build and run it:

`cd rivr-cookbook`

`./gradlew jettyRun`

The VoiceXML dialogue should be available at 
[http://localhost:8080/rivr-cookbook/dialogue](http://localhost:8080/rivr-cookbook/dialogue)

To stop the application, press Control-C in the console.

