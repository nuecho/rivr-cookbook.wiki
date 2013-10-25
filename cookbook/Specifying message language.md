

For each message turn, you can set the `language` field:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/message-language/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
//Play a synthesis message in another language
MessageTurn messageTurn = new MessageTurn("synthesis-french-message",
                                          new SynthesisText("Ceci est un message."));
messageTurn.setLanguage("fr-CA");
DialogueUtils.doTurn(context, messageTurn);
```


This can also be done globally at the VoiceXML level:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/message-language/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
//Alternatively, you can change the default VoiceXML language. This is done in the context.
//This will change the language for all up coming message for which no language has been set. 
context.setLanguage("fr-CA");

MessageTurn otherMessageTurn = new MessageTurn("synthesis-french-message",
                                               new SynthesisText("Ceci est un autre message."));
DialogueUtils.doTurn(context, otherMessageTurn);

MessageTurn yetAnotherMessageTurn = new MessageTurn("synthesis-french-message",
                                                    new SynthesisText("Et encore un."));
DialogueUtils.doTurn(context, yetAnotherMessageTurn);
```



---------------------------

#### Running this example
You can [download](https://github.com/nuecho/rivr-cookbook/archive/message-language.zip) or [browse](https://github.com/nuecho/rivr-cookbook/tree/message-language) the complete code for this example at GitHub.This is a complete working application that you can build and run for yourself.

You can also clone the Rivr Cookbook repository and checkout this example:

`git clone -b message-language git@github.com:nuecho/rivr-cookbook.git`

Then, to build and run it:

`cd rivr-cookbook`

`./gradlew jettyRun`

The VoiceXML dialogue should be available at 
[http://localhost:8080/rivr-cookbook/dialogue](http://localhost:8080/rivr-cookbook/dialogue)

To stop the application, press Control-C in the console.

