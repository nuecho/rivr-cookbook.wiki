

To play a prerecorded audio file, an `AudioFile` object is needed. This object can be created by 
a factory method.  Here, since we want to play an audio file from a location (URI or path), we will use the
`AudioFile.fromLocation()` method.  This `AudioFile` must then be used in a `Message` output turn:

>    [Dialogue.java](http://gl.s.nuecho.com/rivr/cookbook/blob/message-audio-file/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
//Play an audio file
String recordingLocation = context.getContextPath() + "/audio/test.wav";
Message message = new Message("recording-message", AudioFile.fromLocation(recordingLocation));
DialogueUtils.doTurn(message, context);
```


Note that here, the path of the audio file will be based on the _context path_, i.e. the path under which the application 
is deployed on the web application server.  The context path is exposed as a property of the `VoiceXmlDialogueContext`.


---------------------------

#### Running this example
You can [browse](http://gl.s.nuecho.com/rivr/cookbook/tree/message-audio-file) the complete code for this example at GitHub.This is a complete working application that you can build and run for yourself.

You can also clone the Rivr Cookbook repository and checkout this example:

`git clone -b message-audio-file git@gl.s.nuecho.com:rivr/cookbook.git`

Then, to build and run it:

`cd cookbook`

`./gradlew jettyRun`

The VoiceXML dialogue should be available at 
[http://localhost:8080/rivr-cookbook/dialogue](http://localhost:8080/rivr-cookbook/dialogue)

To stop the application, press Control-C in the console.

