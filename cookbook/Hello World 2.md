

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/hello-world-2/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
    @Override
    public VoiceXmlLastTurn run(VoiceXmlFirstTurn firstTurn, VoiceXmlDialogueContext context) {

        JsonObjectBuilder resultObjectBuilder = JsonUtils.createObjectBuilder();
        String status;

        try {
            // Play a prompt
            MessageTurn turn = new MessageTurn("message", new SynthesisText("Hello World!"));
            VoiceXmlInputTurn inputTurn = DialogueUtils.doTurn(context, turn);

            // Handling hangup or error events
            List<VoiceXmlEvent> events = inputTurn.getEvents();
            if (events.isEmpty()) {
                status = "Normal";
            } else if (hasEvent(CONNECTION_DISCONNECT_HANGUP, events)) {
                status = "HangUp";
            } else if (hasEvent(ERROR, events)) {
                status = "PlatformError";
                VoiceXmlEvent errorEvent = getEvent(ERROR, events);
                resultObjectBuilder.add("eventName", errorEvent.getName());
                resultObjectBuilder.add("eventMessage", errorEvent.getMessage());
            } else {
                status = "Unknown";
            }
        } catch (InterruptedException exception) {
            Thread.currentThread().interrupt();
            status = "Interrupted";
        } catch (Throwable throwable) {
            status = "SystemError";
            context.getLogger().error("Error during dialogue execution", throwable);
            resultObjectBuilder.add("error", ResultUtils.toJson(throwable));
        }

        resultObjectBuilder.add("status", status);
        VariableDeclarationList variables = VariableDeclarationList.create(resultObjectBuilder.build());

        return new VoiceXmlExitTurn("result", variables);
    }
}
```



---------------------------

#### Running this example
You can [download](https://github.com/nuecho/rivr-cookbook/archive/hello-world-2.zip) or [browse](https://github.com/nuecho/rivr-cookbook/tree/hello-world-2) the complete code for this example at GitHub.This is a complete working application that you can build and run for yourself.

You can also clone the Rivr Cookbook repository and checkout this example:

`git clone -b hello-world-2 git@github.com:nuecho/rivr-cookbook.git`

Then, to build and run it:

`cd rivr-cookbook`

`./gradlew jettyRun`

The VoiceXML dialogue should be available at 
[http://localhost:8080/rivr-cookbook/dialogue](http://localhost:8080/rivr-cookbook/dialogue)

To stop the application, press Control-C in the console.



