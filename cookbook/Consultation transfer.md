

First, we need to prepare the interaction:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/transfer-consultation/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
//Consultation transfer
ConsultationTransferTurn consultationTransferTurn =
        new ConsultationTransferTurn("consultation-transfer", "sip:test@example.com");
Recording music = new Recording(context.getContextPath() + "/audio/music.wav");
consultationTransferTurn.setTransferAudio(music);
consultationTransferTurn.setConnectTimeout(TimeValue.seconds(30));
VoiceXmlInputTurn inputTurn = DialogueUtils.doTurn(context, consultationTransferTurn);
```


Now we have to deal with the result.  First, we check for events:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/transfer-consultation/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
if (hasEvent(CONNECTION_DISCONNECT_TRANSFER, inputTurn.getEvents())) {
    context.getLogger().info("Transfer done");
} else if (hasEvent(CONNECTION_DISCONNECT_HANGUP, inputTurn.getEvents())) {
    context.getLogger().info("User hung up during the transfer.");
} else if (hasEvent(ERROR, inputTurn.getEvents())) {
    context.getLogger().info("Something went wrong with the transfer.");
```


Then, we check the status code:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/transfer-consultation/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
} else {
    TransferStatusInfo transferStatusInfo = inputTurn.getTransferResult();
    String statusCode = transferStatusInfo.getStatus().getStatusCode();

    if (statusCode.equals(NO_ANSWER)) {
        context.getLogger().info("No answer.");
    } else if (statusCode.equals(BUSY)) {
        context.getLogger().info("Busy.");
    } else if (statusCode.equals(NETWORK_BUSY)) {
        context.getLogger().info("Network Busy.");
    } else {
        context.getLogger().info("Other status: " + statusCode);
    }
}
```



---------------------------

#### Running this example
You can [download](https://github.com/nuecho/rivr-cookbook/archive/transfer-consultation.zip) or [browse](https://github.com/nuecho/rivr-cookbook/tree/transfer-consultation) the complete code for this example at GitHub.This is a complete working application that you can build and run for yourself.

You can also clone the Rivr Cookbook repository and checkout this example:

`git clone -b transfer-consultation git@github.com:nuecho/rivr-cookbook.git`

Then, to build and run it:

`cd rivr-cookbook`

`./gradlew jettyRun`

The VoiceXML dialogue should be available at 
[http://localhost:8080/rivr-cookbook/dialogue](http://localhost:8080/rivr-cookbook/dialogue)

To stop the application, press Control-C in the console.


