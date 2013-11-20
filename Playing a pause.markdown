

The `Pause` audio item is a way to generate a pause (i.e. a <break> element in VoiceXML).  The duration of the pause must be specified with a `Duration` which has some factory methods.

>    [Dialogue.java](http://gl.s.nuecho.com/rivr/cookbook/blob/message-pause/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
//Play a half-second pause
Message message = new Message("pause",
                              new SpeechSynthesis("This example shows how to"),
                              new Pause(Duration.milliseconds(500)),
                              new SpeechSynthesis("play a pause."));
DialogueUtils.doTurn(message, context);
```



---------------------------

#### Running this example
You can [browse](http://gl.s.nuecho.com/rivr/cookbook/tree/message-pause) the complete code for this example at GitHub.This is a complete working application that you can build and run for yourself.

You can also clone the Rivr Cookbook repository and checkout this example:

`git clone -b message-pause git@gl.s.nuecho.com:rivr/cookbook.git`

Then, to build and run it:

`cd cookbook`

`./gradlew jettyRun`

The VoiceXML dialogue should be available at 
[http://localhost:8080/rivr-cookbook/dialogue](http://localhost:8080/rivr-cookbook/dialogue)

To stop the application, press Control-C in the console.

