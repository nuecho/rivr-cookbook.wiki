

This example shows how to extract HTTP parameters and used them in a dialogue. The parameters can be passed in the query string (e.g. `http://localhost:8080/rivr-cookbook/dialogue?name=value`) or in the body of the request (content-type: application/x-www-form-urlencoded), such as a POST.

HTTP parameters can be obtained in the [`VoiceXmlFirstTurn`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/first/VoiceXmlFirstTurn.html) with the [`getParameters`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/first/VoiceXmlFirstTurn.html#getParameters()) method:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/http-parameters/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
Map<String, String> parameters = firstTurn.getParameters();
```


Here, we use the parameters names and values to play a message:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/http-parameters/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
List<AudioItem> audioItems = new ArrayList<AudioItem>();
for (Entry<String, String> entry : parameters.entrySet()) {
    SpeechSynthesis speechSynthesis = new SpeechSynthesis("Parameter " + entry.getKey() + " has value " + entry.getValue() + ". ");
    audioItems.add(speechSynthesis);
}

Message outputTurn = new Message("message", audioItems);
DialogueUtils.doTurn(outputTurn, context);
```



---------------------------

#### Running this example
You can [download](https://github.com/nuecho/rivr-cookbook/archive/http-parameters.zip) or [browse](https://github.com/nuecho/rivr-cookbook/tree/http-parameters) the complete code for this example at GitHub.This is a complete working application that you can build and run for yourself.

You can also clone the Rivr Cookbook repository and checkout this example:

`git clone -b http-parameters git@github.com:nuecho/rivr-cookbook.git`

Then, to build and run it:

`cd rivr-cookbook`

`./gradlew jettyRun`

The VoiceXML dialogue should be available at 
[http://localhost:8080/rivr-cookbook/dialogue](http://localhost:8080/rivr-cookbook/dialogue)

To stop the application, press Control-C in the console.


