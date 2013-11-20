

To play a speech synthesis message (a.k.a. text-to-speech or TTS), a `SpeechSynthesis` object is needed:

>    [Dialogue.java](http://gl.s.nuecho.com/rivr/cookbook/blob/message-speech-synthesis/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
Message message = new Message("synthesis-message", new SpeechSynthesis("This is a message"));
DialogueUtils.doTurn(message, context);
```



---------------------------

#### Running this example
You can [browse](http://gl.s.nuecho.com/rivr/cookbook/tree/message-speech-synthesis) the complete code for this example at GitHub.This is a complete working application that you can build and run for yourself.

You can also clone the Rivr Cookbook repository and checkout this example:

`git clone -b message-speech-synthesis git@gl.s.nuecho.com:rivr/cookbook.git`

Then, to build and run it:

`cd cookbook`

`./gradlew jettyRun`

The VoiceXML dialogue should be available at 
[http://localhost:8080/rivr-cookbook/dialogue](http://localhost:8080/rivr-cookbook/dialogue)

To stop the application, press Control-C in the console.

