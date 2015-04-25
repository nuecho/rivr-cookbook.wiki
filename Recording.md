

This example shows how to record a message from the caller.

First, a [`Recording`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/output/Recording.html) object must be created:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-recording/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
Recording recording = new Recording();
```


This object allows us to define the recording behaviour. The `beep` property will make the beginning of the recording
start with a beep:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-recording/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
recording.setBeep(true);
```


The `postAudioToServer` (defaults to `true`, explicitly set here for the tutorial purpose) instructs the VoiceXML platform
to send back the audio file of the recording back to the server. Doing so will allow the dialogue to manipulate the payload of
the recording (typically: write the audio file on the filesystem):

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-recording/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
recording.setPostAudioToServer(true);
```


Note: Sending the audio file to the server is not the only thing you can do with a recording. The `clientSideAssignationDestination` property can be set in
order to store the audio file in a VoiceXML variable (i.e. on the platform, the client-side) and be played later in the dialogue using an [`AudioFile`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/output/audio/AudioFile.html)
built from an expression. See [[Recording with playback]] for more info.

The `type` property sets the audio file format:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-recording/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
recording.setType("audio/x-wav");
```


The `finalSilence` property specifies the silence duration required to stop the recording.

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-recording/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
recording.setFinalSilence(Duration.seconds(2));
```


If the `dtmfTerm` property is set, the caller can stop the recording by pressing any DTMF key:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-recording/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
recording.setDtmfTerm(true);
```


The `maxTime` property limits the duration of the recording:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-recording/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
recording.setMaximumTime(Duration.seconds(20));
```


Once we have our [`Recording`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/output/Recording.html) we can build our interaction turn:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-recording/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
SpeechSynthesis synthesisText = new SpeechSynthesis("Say your message after the beep.");
Interaction interaction = interaction("record")
        .addPrompt(synthesisText)
        .build(recording, Duration.seconds(5));
```


The turn is then processed as usual:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-recording/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
VoiceXmlInputTurn inputTurn = DialogueUtils.doTurn(interaction, context);
```


If the recording succeeded, the `recordingInfo` property will be set in the [`InputTurn`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/core/channel/InputTurn.html):

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-recording/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
if (inputTurn.getRecordingInfo() != null) {
```


The [`RecordingInfo`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/input/RecordingInfo.html) exposes meta-data of the recording:

* `dtmfTerm`: If the recording ended because the user pressed a DTMF key, this property will contain the latter key.
* `duration`: This contains the duration of the recording (in milliseconds).
* `maxTime`: This property is set to `true` is maximum duration is reached.

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-recording/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
RecordingInfo recordingInfo = inputTurn.getRecordingInfo();
logger.info("DTMF term char: " + recordingInfo.getDtmfTerm());
logger.info("Maximum time reached: " + recordingInfo.isMaxTime());
logger.info("Recording duration: " + recordingInfo.getDuration());
```


The [`RecordingInfo`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/input/RecordingInfo.html) also contains the recording itself in the `file` property.

* `contentType`: This property contains the the audio file format (e.g. "audio/x-wav").
* `content`: This is the audio file itself, exposed as a `byte[]`.
* `name`: This property contains the filename of the recording, as sent by the VoiceXML platform.

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-recording/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
FileUpload file = recordingInfo.getFile();
logger.info("Recording filename: " + file.getName());
logger.info("Recording type: " + file.getContentType());
logger.info("Recording size: " + file.getContent().length);
```


We show in this example how to store the file on disk (on the server-side).

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-recording/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
File temporaryDirectory = new File(System.getProperty("java.io.tmpdir"));
File outputFile = new File(temporaryDirectory, "recording.wav");
logger.info("Writing audio file to: " + outputFile.getAbsolutePath());
OutputStream outputStream = new FileOutputStream(outputFile);
outputStream.write(file.getContent());
outputStream.close();
```


Note that you must also check for the `no-input` event as the user might have remained silence and no message
has been recorded:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-recording/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
} else if (VoiceXmlEvent.hasEvent(VoiceXmlEvent.NO_INPUT, inputTurn.getEvents())) {
    logger.info("Timeout.");
}
```



---------------------------

#### Running this example
You can [download](https://github.com/nuecho/rivr-cookbook/archive/simple-recording.zip) or [browse](https://github.com/nuecho/rivr-cookbook/tree/simple-recording) the complete code for this example at GitHub.This is a complete working application that you can build and run for yourself.

You can also clone the Rivr Cookbook repository and checkout this example:

`git clone -b simple-recording git@github.com:nuecho/rivr-cookbook.git`

Then, to build and run it:

`cd rivr-cookbook`

`./gradlew jettyRun`

The VoiceXML dialogue should be available at 
[http://localhost:8080/rivr-cookbook/dialogue](http://localhost:8080/rivr-cookbook/dialogue)

To stop the application, press Control-C in the console.

