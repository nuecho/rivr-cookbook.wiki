

It is possible to play altenate content whenever an audio cannot be played (i.e. fetch problem, bad file format, etc). The
alternate text can be specified as the second argument of the [`fromLocation`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/output/audio/AudioFile.html#fromLocation(java.lang.String,%20java.lang.String)) factory method:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/message-audio-file-with-alternate/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
//Play an audio file with alternate content
String recordingLocation = context.getContextPath() + "/audio/test.wav";
String alternateText = "This message is played because the audio file could not be fetched";
AudioFile audioFile = AudioFile.fromLocation(recordingLocation, alternateText);
Message message = new Message("recording-message", audioFile);
DialogueUtils.doTurn(message, context);
```


The alternate text can either be a `String` or a [`SpeechSynthesis`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/output/audio/SpeechSynthesis.html). Either way, it will generate synthetized speech.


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

