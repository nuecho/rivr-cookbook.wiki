

GVP Session ID is exposed under `session.com.genesyslab.sessionid`.  We use a `ScriptExecutionTurn` to retrieve it:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/genesys-gvp-session-id/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
@Override
public VoiceXmlLastTurn run(VoiceXmlFirstTurn firstTurn, VoiceXmlDialogueContext context)
        throws Exception {

    VariableDeclarationList variables = new VariableDeclarationList();
    variables.addVariable(new VariableDeclaration("sessionId", "session.com.genesyslab.sessionid"));

    ScriptExecutionTurn scriptTurn = new ScriptExecutionTurn("get-session-id");
    scriptTurn.setVariables(variables);

    VoiceXmlInputTurn inputTurn = DialogueUtils.doTurn(context, scriptTurn);

    JsonObject result = (JsonObject) inputTurn.getJsonValue();
    context.getLogger().info("Session ID: " + result.getString("sessionId"));

    //end of dialogue
    return new VoiceXmlExitTurn("exit");
}
```



---------------------------

#### Running this example
You can [download](https://github.com/nuecho/rivr-cookbook/archive/genesys-gvp-session-id.zip) or [browse](https://github.com/nuecho/rivr-cookbook/tree/genesys-gvp-session-id) the complete code for this example at GitHub.This is a complete working application that you can build and run for yourself.

You can also clone the Rivr Cookbook repository and checkout this example:

`git clone -b genesys-gvp-session-id git@github.com:nuecho/rivr-cookbook.git`

Then, to build and run it:

`cd rivr-cookbook`

`./gradlew jettyRun`

The VoiceXML dialogue should be available at 
[http://localhost:8080/rivr-cookbook/dialogue](http://localhost:8080/rivr-cookbook/dialogue)

To stop the application, press Control-C in the console.

