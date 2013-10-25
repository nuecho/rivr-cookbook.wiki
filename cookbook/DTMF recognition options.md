

This example shows how to tune DTMF recognition.  The parameters describe here are explained in detail in the VoiceXML specification,
[Section 6.3.3](http://www.w3.org/TR/voicexml20/#dml6.3.3) and [Appendix D - Timing Properties / DTMF Grammar](http://www.w3.org/TR/voicexml20/#L9212)

Let's start by having a grammar accepting a DTMF string between 5 and 10 digits long.

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/dtmf-options/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
GrammarItem dtmfGrammar = new GrammarReference("builtin:dtmf/digits?minlength=5&maxlength=10");
DtmfRecognitionConfiguration dtmfRecognitionConfiguration =
        new DtmfRecognitionConfiguration(dtmfGrammar);
```


Now let's configure the _inter-digit time-out_, i.e. the maximum pause duration between the input of two consecutive digits before the input is considered finished.

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/dtmf-options/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
dtmfRecognitionConfiguration.setInterDigitTimeout(TimeValue.seconds(2));
```


Another option you can configure is the DTMF _term char_, i.e. the DMTF key the caller can press in order to terminate the input.
This is the DTMF equivalent of the _Enter_ key.  So the user can press the DTMF _term char_ once the input is done,
not having to wait for the _inter-digit time-out_.

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/dtmf-options/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
dtmfRecognitionConfiguration.setTermChar("*");
```


The last parameter is _term time-out_, i.e. the time given to enter the term char once
when no other character can be accepted (in our exemple, after the 10th digit).  The idea is to put a value
for _term time-out_ that is shorter than _inter-digit time-out_ value.

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/dtmf-options/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
dtmfRecognitionConfiguration.setTermTimeout(TimeValue.milliseconds(800));
```


The `DtmfRecognitionConfiguration` can now be used to build the `InteractionTurn`.
Note that the time-out specify here (2 seconds) is the _no-input time-out_ (or simply _timeout_ in the VoiceXML terminology):

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/dtmf-options/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
InteractionBuilder builder = InteractionBuilder.newInteractionBuilder("get-dtmf");
InteractionTurn interactionTurn =
        builder.addPrompt(new SynthesisText("Type a number between 5 and 10 digits long."))
               .build(dtmfRecognitionConfiguration, TimeValue.seconds(5));
```


You can then perform the DTMF recognition by executing the turn:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/dtmf-options/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
VoiceXmlInputTurn inputTurn = DialogueUtils.doTurn(context, interactionTurn);

Logger logger = context.getLogger();
if (inputTurn.getRecognitionInfo() != null) {
    JsonArray recognitionResult = inputTurn.getRecognitionInfo().getRecognitionResult();
    //Extracting the "interpretation" of the first recognition hypothesis. 
    String number = recognitionResult.getJsonObject(0).getString("interpretation");
    logger.info("Number entered: " + number);
} else if (VoiceXmlEvent.hasEvent(VoiceXmlEvent.NO_INPUT, inputTurn.getEvents())) {
    logger.info("Timeout.");
} else if (VoiceXmlEvent.hasEvent(VoiceXmlEvent.NO_MATCH, inputTurn.getEvents())) {
    logger.info("No-match.");
}
```



---------------------------

#### Running this example
You can [download](https://github.com/nuecho/rivr-cookbook/archive/dtmf-options.zip) or [browse](https://github.com/nuecho/rivr-cookbook/tree/dtmf-options) the complete code for this example at GitHub.This is a complete working application that you can build and run for yourself.

You can also clone the Rivr Cookbook repository and checkout this example:

`git clone -b dtmf-options git@github.com:nuecho/rivr-cookbook.git`

Then, to build and run it:

`cd rivr-cookbook`

`./gradlew jettyRun`

The VoiceXML dialogue should be available at 
[http://localhost:8080/rivr-cookbook/dialogue](http://localhost:8080/rivr-cookbook/dialogue)

To stop the application, press Control-C in the console.

