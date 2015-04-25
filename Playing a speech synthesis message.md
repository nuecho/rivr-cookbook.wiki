

To play a speech synthesis message (a.k.a. text-to-speech or TTS), a [`SpeechSynthesis`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/output/audio/SpeechSynthesis.html) object is needed:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/message-speech-synthesis/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
Message message = new Message("synthesis-message", new SpeechSynthesis("This is a message"));
DialogueUtils.doTurn(message, context);
```



---------------------------

#### Running this example
You can [download](https://github.com/nuecho/rivr-cookbook/archive/message-speech-synthesis.zip) or [browse](https://github.com/nuecho/rivr-cookbook/tree/message-speech-synthesis) the complete code for this example at GitHub.This is a complete working application that you can build and run for yourself.

You can also clone the Rivr Cookbook repository and checkout this example:

`git clone -b message-speech-synthesis git@github.com:nuecho/rivr-cookbook.git`

Then, to build and run it:

`cd rivr-cookbook`

`./gradlew jettyRun`

The VoiceXML dialogue should be available at 
[http://localhost:8080/rivr-cookbook/dialogue](http://localhost:8080/rivr-cookbook/dialogue)

To stop the application, press Control-C in the console.

