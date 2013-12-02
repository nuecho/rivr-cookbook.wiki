

First, we need to disable to fetchaudio property.  Maybe the platform default is already empty, but to make sure:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/message-barge-in/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
//Sets the fetch-audio to empty. This overrides some platform default settings.  
// The idea is that we do not want fetch audio set because it would prevent the message to be queued.
context.getFetchConfiguration().getDocumentFetchConfiguration().setFetchAudio("");
```


Then, we can queue the message with the barge-in flag set.

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/message-barge-in/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
String messageText = "This is a barge-in message that can be interrupted.";
Message message = new Message("barge-in-message", new SpeechSynthesis(messageText));
//Controls the barge-in flag:
//   If barge-in is set to true, this message may be interrupted with DTMF or speech input 
//     if this turn is followed by an interaction.
//   If set to false, the prompt cannot be interrupted.
message.setBargeIn(true);
DialogueUtils.doTurn(message, context);
```


Now, in the next interaction, the VoiceXML prompt queue will be flush because we are entering a _waiting state_.  Since barge-in flag was set,
the user can press a digit during the message and the interaction will complete.

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/message-barge-in/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
DtmfRecognition configuration = new DtmfRecognition(new GrammarReference("builtin:dtmf/digits"));
Interaction interaction = interaction("interaction")
        .addPrompt(configuration, new SpeechSynthesis("Enter a digit."))
        .build(configuration, Duration.seconds(5));
DialogueUtils.doTurn(interaction, context);
```



---------------------------

#### Running this example
You can [download](https://github.com/nuecho/rivr-cookbook/archive/message-barge-in.zip) or [browse](https://github.com/nuecho/rivr-cookbook/tree/message-barge-in) the complete code for this example at GitHub.This is a complete working application that you can build and run for yourself.

You can also clone the Rivr Cookbook repository and checkout this example:

`git clone -b message-barge-in git@github.com:nuecho/rivr-cookbook.git`

Then, to build and run it:

`cd rivr-cookbook`

`./gradlew jettyRun`

The VoiceXML dialogue should be available at 
[http://localhost:8080/rivr-cookbook/dialogue](http://localhost:8080/rivr-cookbook/dialogue)

To stop the application, press Control-C in the console.


