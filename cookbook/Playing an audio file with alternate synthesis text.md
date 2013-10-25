

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/message-audio-file-with-alternate/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
//Play an audio file with alternate content
String recordingLocation = context.getContextPath() + "/audio/test.wav";
String message = "This message is played because the audio file could not be fetched";
SynthesisText alternateText = new SynthesisText(message);
MessageTurn messageTurn = new MessageTurn("recording-message", new Recording(recordingLocation,
                                                                             alternateText));
DialogueUtils.doTurn(context, messageTurn);
```



---------------------------

#### Running this example
You can [download](https://github.com/nuecho/rivr-cookbook/archive/message-audio-file-with-alternate.zip) or [browse](https://github.com/nuecho/rivr-cookbook/tree/message-audio-file-with-alternate) the complete code for this example at GitHub.This is a complete working application that you can build and run for yourself.

You can also clone the Rivr Cookbook repository and checkout this example:

`git clone -b message-audio-file-with-alternate git@github.com:nuecho/rivr-cookbook.git`

Then, to build and run it:

`cd rivr-cookbook`

`./gradlew jettyRun`

The VoiceXML dialogue should be available at 
[http://localhost:8080/rivr-cookbook/dialogue](http://localhost:8080/rivr-cookbook/dialogue)

To stop the application, press Control-C in the console.

