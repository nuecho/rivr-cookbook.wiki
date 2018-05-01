

This example shows how to collect a DTMF string from the caller. It involves the [`Interaction`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/output/Interaction.html) turn which is created using the [`Interaction.Builder`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/output/Interaction.Builder.html).

The first thing we need to do is to create the [`DtmfRecognition`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/output/DtmfRecognition.html). This object contains the DTMF grammar used for DTMF recognition.
There are a few [built-in grammars](http://www.w3.org/TR/voicexml20/#dmlABuiltins) specified in the VoiceXML specification. We are going to use `digits`.

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-dtmf-interaction/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
GrammarItem dtmfGrammar = new GrammarReference("builtin:dtmf/digits");
DtmfRecognition dtmfRecognition = new DtmfRecognition(dtmfGrammar);
```


Then we need to build the interaction. We are going to instanciate an [`Interaction.Builder`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/output/Interaction.Builder.html) for this task. There is two ways to get the [`Interaction.Builder`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/output/Interaction.Builder.html) object:

1. by calling the static method [`interaction`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/output/OutputTurns.html#interaction(java.lang.String))
2. by using the constructor of [`Interaction.Builder`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/output/Interaction.Builder.html#Interaction.Builder(java.lang.String)) directly

We'll use the first method.

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-dtmf-interaction/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
Interaction interaction = interaction("get-dtmf")
```


Note that we've used a static import for the [`interaction`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/core/test/TestDialogueChannel.html#interaction(java.lang.String)) method:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-dtmf-interaction/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
import static com.nuecho.rivr.voicexml.turn.output.OutputTurns.*;
```


Then we need to specify the prompts that we are going to use. This is done with the [`addPrompt`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/output/Interaction.Builder.html#addPrompt(com.nuecho.rivr.voicexml.turn.output.audio.AudioItem...)) method. Here we just use a [`SpeechSynthesis`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/output/audio/SpeechSynthesis.html) message.

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-dtmf-interaction/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
.addPrompt(new SpeechSynthesis("Type a number."))
```


To create the [`Interaction`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/output/Interaction.html) itself, we invoke the [`build`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/output/Interaction.Builder.html#build(com.nuecho.rivr.voicexml.turn.output.DtmfRecognition,%20com.nuecho.rivr.core.util.Duration,%20com.nuecho.rivr.voicexml.turn.output.audio.AudioItem...)) method and we pass the [`DtmfRecognition`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/output/DtmfRecognition.html) object, meaning that we want to
perform DTMF recognition immediately after prompts are played. We also need to specify the time-out value, i.e. the time before a `no-input` event is raised.

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-dtmf-interaction/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
.build(dtmfRecognition, Duration.seconds(5));
```


Now that we have an [`Interaction`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/output/Interaction.html), we can execute it and receive the [`InputTurn`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/core/channel/InputTurn.html) which contains the result of this interaction.

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-dtmf-interaction/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
VoiceXmlInputTurn inputTurn = DialogueUtils.doTurn(interaction, context);
```


We now need to inspect the result in order to know what has been done by the user. We are going to deal with the following two outcomes

1. The user has typed a number
2. The user hasn't enter anything

Actually, other outcomes are possible (e.g. hang-up, error) but we'll ignore that for now for the sake of simplicity.
The [`InputTurn`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/core/channel/InputTurn.html) contains a `recognitionInfo` property which gives us acces to the recognition result.

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/simple-dtmf-interaction/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
Logger logger = context.getLogger();
if (inputTurn.getRecognitionInfo() != null) {
    JsonArray recognitionResult = inputTurn.getRecognitionInfo().getRecognitionResult();
    //Extracting the "interpretation" of the first recognition hypothesis. 
    String number = recognitionResult.getJsonObject(0).getString("interpretation");
    logger.info("Number entered: " + number);
} else if (VoiceXmlEvent.hasEvent(VoiceXmlEvent.NO_INPUT, inputTurn.getEvents())) {
    logger.info("Timeout.");
}
```



---------------------------

#### Running this example
You can [download](https://github.com/nuecho/rivr-cookbook/archive/simple-dtmf-interaction.zip) or [browse](https://github.com/nuecho/rivr-cookbook/tree/simple-dtmf-interaction) the complete code for this example at GitHub.This is a complete working application that you can build and run for yourself.

You can also clone the Rivr Cookbook repository and checkout this example:

`git clone -b simple-dtmf-interaction git@github.com:nuecho/rivr-cookbook.git`

Then, to build and run it:

`cd rivr-cookbook`

`./gradlew jettyRun`

The VoiceXML dialogue should be available at 
[http://localhost:8080/rivr-cookbook/dialogue](http://localhost:8080/rivr-cookbook/dialogue)

To stop the application, press Control-C in the console.

