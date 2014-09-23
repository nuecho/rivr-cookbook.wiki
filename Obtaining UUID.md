
Genesys GVP Call UUID is exposed under `session.connection.uuid`.
Avaya AEP UCID is exposed under `session.avaya.ucid`. We use a `Script` turn to retrieve it:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/genesys-gvp-uuid/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
@Override
public VoiceXmlLastTurn run(VoiceXmlFirstTurn firstTurn, VoiceXmlDialogueContext context)
        throws Exception {

    VariableList variables = new VariableList();
    variables.addWithExpression("uuid", "session.connection.uuid");

    Script script = new Script("get-uuid");
    script.setVariables(variables);

    VoiceXmlInputTurn inputTurn = DialogueUtils.doTurn(script, context);

    JsonObject result = (JsonObject) inputTurn.getJsonValue();
    context.getLogger().info("UUID: " + result.getString("uuid"));

    //end of dialogue
    return new Exit("exit");
}
```



---------------------------

#### Running this example
You can [download](https://github.com/nuecho/rivr-cookbook/archive/genesys-gvp-uuid.zip) or [browse](https://github.com/nuecho/rivr-cookbook/tree/genesys-gvp-uuid) the complete code for this example at GitHub.This is a complete working application that you can build and run for yourself.

You can also clone the Rivr Cookbook repository and checkout this example:

`git clone -b genesys-gvp-uuid git@github.com:nuecho/rivr-cookbook.git`

Then, to build and run it:

`cd rivr-cookbook`

`./gradlew jettyRun`

The VoiceXML dialogue should be available at 
[http://localhost:8080/rivr-cookbook/dialogue](http://localhost:8080/rivr-cookbook/dialogue)

To stop the application, press Control-C in the console.

