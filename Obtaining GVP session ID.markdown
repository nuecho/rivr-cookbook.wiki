

GVP Session ID is exposed under `session.com.genesyslab.sessionid`.  We use a `Script` turn to retrieve it:

>    [Dialogue.java](http://gl.s.nuecho.com/rivr/cookbook/blob/genesys-gvp-session-id/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
@Override
public VoiceXmlLastTurn run(VoiceXmlFirstTurn firstTurn, VoiceXmlDialogueContext context)
        throws Exception {

    VariableList variables = new VariableList();
    variables.addWithExpression("sessionId", "session.com.genesyslab.sessionid");

    Script script = new Script("get-session-id");
    script.setVariables(variables);

    VoiceXmlInputTurn inputTurn = DialogueUtils.doTurn(script, context);

    JsonObject result = (JsonObject) inputTurn.getJsonValue();
    context.getLogger().info("Session ID: " + result.getString("sessionId"));

    //end of dialogue
    return new Exit("exit");
}
```



---------------------------

#### Running this example
You can [browse](http://gl.s.nuecho.com/rivr/cookbook/tree/genesys-gvp-session-id) the complete code for this example at GitHub.This is a complete working application that you can build and run for yourself.

You can also clone the Rivr Cookbook repository and checkout this example:

`git clone -b genesys-gvp-session-id git@gl.s.nuecho.com:rivr/cookbook.git`

Then, to build and run it:

`cd cookbook`

`./gradlew jettyRun`

The VoiceXML dialogue should be available at 
[http://localhost:8080/rivr-cookbook/dialogue](http://localhost:8080/rivr-cookbook/dialogue)

To stop the application, press Control-C in the console.

