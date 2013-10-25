

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/message-multiple-items/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
//Play a speech synthesis message and an audio file
String recordingLocation = context.getContextPath() + "/audio/test.wav";
MessageTurn messageTurn = new MessageTurn("mixed-messages",
                                          new SynthesisText("This is a message"),
                                          new Recording(recordingLocation));
DialogueUtils.doTurn(context, messageTurn);
```



---------------------------

#### Running this example
You can [download](https://github.com/nuecho/rivr-cookbook/archive/message-multiple-items.zip) or [browse](https://github.com/nuecho/rivr-cookbook/tree/message-multiple-items) the complete code for this example at GitHub.This is a complete working application that you can build and run for yourself.

You can also clone the Rivr Cookbook repository and checkout this example:

`git clone -b message-multiple-items git@github.com:nuecho/rivr-cookbook.git`

Then, to build and run it:

`cd rivr-cookbook`

`./gradlew jettyRun`

The VoiceXML dialogue should be available at 
[http://localhost:8080/rivr-cookbook/dialogue](http://localhost:8080/rivr-cookbook/dialogue)

To stop the application, press Control-C in the console.

