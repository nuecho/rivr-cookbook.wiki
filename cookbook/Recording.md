

This example shows how to record a message from the caller.

First, a `RecordingConfiguration` object must be created:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-recording/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
RecordingConfiguration recordingConfiguration = new RecordingConfiguration();
```


This object allows us to define the recording behaviour.  The `beep` property will make the beginning of the recording
start with a beep:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-recording/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
recordingConfiguration.setBeep(true);
```


The `postAudioToServer` (defaults to `true`, explicitly set here for the tutorial purpose) instructs the VoiceXML platform
to send back the audio file of the recording back to the server.  Doing so will allow the dialogue to manipulate the payload of
the recording (typically: write the audio file on the filesystem):

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-recording/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
recordingConfiguration.setPostAudioToServer(true);
```


Note: Sending the audio file to the server is not the only thing you can do with a recirding. The `clientSideAssignationDestination` property can be set in
order to store the audio file in a VoiceXML variable (i.e. on the platform, the client-side) and be played later in the dialogue using a `ClientSideRecording`
audio item.  See [[Recording with playback]] for more info.

The `type` property sets the audio file format:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-recording/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
recordingConfiguration.setType("audio/x-wav");
```


The `finalSilence` property specifies the silence duration required to stop the recording.

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-recording/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
recordingConfiguration.setFinalSilence(TimeValue.seconds(2));
```


If the `dtmfTerm` property is set, the caller can stop the recording by pressing any DTMF key:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-recording/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
recordingConfiguration.setDtmfTerm(true);
```


The `maxTime` property limits the duration of the recording:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-recording/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
recordingConfiguration.setMaximumTime(TimeValue.seconds(20));
```


Once we have our `RecognitionConfiguration` we can build our interaction turn:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-recording/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
SynthesisText synthesisText = new SynthesisText("Say your message after the beep.");
InteractionTurn interactionTurn = InteractionBuilder.newInteractionBuilder("record")
                                                    .addPrompt(synthesisText)
                                                    .build(recordingConfiguration,
                                                           TimeValue.seconds(5));
```


The turn is then processed as usual:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-recording/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
VoiceXmlInputTurn inputTurn = DialogueUtils.doTurn(context, interactionTurn);
```


If the recording succeeded, the `recordingInfo` property will be set in the `InputTurn`:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-recording/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
if (inputTurn.getRecordingInfo() != null) {
```


The `RecordingInfo` exposes meta-data of the recording:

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


The `RecordingInfo` also contains the recording itself in the `recordingData` property.

* `type`: This property contains the the audio file format (e.g. "audio/x-wav").
* `audioPayload`: This is the audio file itself, exposed as a `byte[]`.
* `filename`: This property contains the filename of the recording, as sent by the VoiceXML platform.

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-recording/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
RecordingData recordingData = recordingInfo.getRecordingData();
logger.info("Recording filename: " + recordingData.getFilename());
logger.info("Recording type: " + recordingData.getType());
logger.info("Recording size: " + recordingData.getAudioPayLoad().length);
```


We show in this example how to store the file on disk (on the server-side).

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-recording/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
File temporaryDirectory = new File(System.getProperty("java.io.tmpdir"));
File outputFile = new File(temporaryDirectory, "recording.wav");
logger.info("Writing audio file to: " + outputFile.getAbsolutePath());
OutputStream outputStream = new FileOutputStream(outputFile);
outputStream.write(recordingData.getAudioPayLoad());
outputStream.close();
```

  
Note that you must also check for the `no-input` event as the user might have remained silence and no message
has been recorded:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-recording/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
}
else if (VoiceXmlEvent.hasEvent(VoiceXmlEvent.NO_INPUT, inputTurn.getEvents())) {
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

