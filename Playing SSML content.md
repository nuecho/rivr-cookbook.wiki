

To use SSML for speech synthesis instead of plain old text, use the [`SpeechSynthesis`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/output/audio/SpeechSynthesis.html#SpeechSynthesis(org.w3c.dom.DocumentFragment)) constructor having an `org.w3c.dom.DocumentFragment` argument.
Here's how one could build a SSML document fragment:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/message-ssml/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
//Play SSML content
Document document = DomUtils.createDocument();

Element phonemeElement = document.createElement("phoneme");
phonemeElement.setAttribute("ph", "'rI.v@r");
phonemeElement.setAttribute("alphabet", "x-sampa");
phonemeElement.appendChild(document.createTextNode("Rivr"));

DocumentFragment ssmlFragment = document.createDocumentFragment();
ssmlFragment.appendChild(phonemeElement);

Message message = new Message("ssml-message", new SpeechSynthesis(ssmlFragment));
DialogueUtils.doTurn(message, context);

//end of dialogue
return new Exit("exit");
```


This example would generate the following SSML:

    <phoneme alphabet="x-sampa" ph="rI.v@r">Rivr</phoneme>


---------------------------

#### Running this example
You can [download](https://github.com/nuecho/rivr-cookbook/archive/message-ssml.zip) or [browse](https://github.com/nuecho/rivr-cookbook/tree/message-ssml) the complete code for this example at GitHub.This is a complete working application that you can build and run for yourself.

You can also clone the Rivr Cookbook repository and checkout this example:

`git clone -b message-ssml git@github.com:nuecho/rivr-cookbook.git`

Then, to build and run it:

`cd rivr-cookbook`

`./gradlew jettyRun`

The VoiceXML dialogue should be available at 
[http://localhost:8080/rivr-cookbook/dialogue](http://localhost:8080/rivr-cookbook/dialogue)

To stop the application, press Control-C in the console.

