

Sometime, it is required to play a message while giving the caller a way to interrupt it and skip the rest of it.  The following example explains how to do that.

First, we need to specify a DTMF grammar accepting a single digit:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/interruptible-message/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
GrammarItem dtmfGrammar = new GrammarReference("builtin:dtmf/digits?length=1");
DtmfRecognitionConfiguration dtmfRecognitionConfiguration =
        new DtmfRecognitionConfiguration(dtmfGrammar);
```


We also reset the DTMF termination character as we want to make the pound key (#) a DTMF input.

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/interruptible-message/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
dtmfRecognitionConfiguration.setTermChar("");
```


Then we create the interaction using the `InteractionBuilder` and we only set the `DtmfRecognitionConfiguration` for the prompt.
There is no parameter in the `build()` method since we do not want to perform recognition once the message is played.

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/interruptible-message/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
InteractionBuilder builder = InteractionBuilder.newInteractionBuilder("interruptible-message");

String text = "You can interrupt this message at any time by pressing any key. "
              + "Here goes a very long message...";

InteractionTurn interactionTurn = builder.addPrompt(dtmfRecognitionConfiguration,
                                                    new SynthesisText(text)).build();
```


If we need to check if the prompt has been interrupted, we can check if we got any DTMF recognition (a digit) or a no-match event (pound or asterisk).

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/interruptible-message/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
VoiceXmlInputTurn inputTurn = DialogueUtils.doTurn(context, interactionTurn);

Logger logger = context.getLogger();
if (inputTurn.getRecognitionInfo() != null
    || VoiceXmlEvent.hasEvent(VoiceXmlEvent.NO_MATCH, inputTurn.getEvents())) {
    logger.info("Message has been interrupted");
} else {
    logger.info("Message has been played completely");
}
```



---------------------------

#### Running this example
You can [download](https://github.com/nuecho/rivr-cookbook/archive/interruptible-message.zip) or [browse](https://github.com/nuecho/rivr-cookbook/tree/interruptible-message) the complete code for this example at GitHub.This is a complete working application that you can build and run for yourself.

You can also clone the Rivr Cookbook repository and checkout this example:

`git clone -b interruptible-message git@github.com:nuecho/rivr-cookbook.git`

Then, to build and run it:

`cd rivr-cookbook`

`./gradlew jettyRun`

The VoiceXML dialogue should be available at 
[http://localhost:8080/rivr-cookbook/dialogue](http://localhost:8080/rivr-cookbook/dialogue)

To stop the application, press Control-C in the console.

