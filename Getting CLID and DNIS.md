

This example shows how to get the CLID (also known as ANI) and DNIS from the VoiceXML platform. To do that, we need to read two read-only
[variables specified by the VoiceXML specification](http://www.w3.org/TR/voicexml20/#dml5.1.4):

> `session.connection.local.uri`

>> This variable is a URI which addresses the local interpreter context device.

> `session.connection.remote.uri`

>> This variable is a URI which addresses the remote caller device.

To create a VoiceXML document reading platform variables, we use the [`Script`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/output/Script.html) turn. This turn will generate a VoiceXML document that will perform the following step:

1. Initialize some variables with some optional expression.
2. Execute an optional script
3. Send back the variables to the server

Here, we will only need to initialize two variables and send the result back to our dialogue, no need for a script here as initial value assignment is enough.
To define the variables and initial expression, we use the [`VariableList`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/VariableList.html) class:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/clid-dnis/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
VariableList variables = new VariableList();
variables.addWithExpression("clid", "session.connection.remote.uri");
variables.addWithExpression("dnis", "session.connection.local.uri");
```


Then we create the [`Script`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/output/Script.html) turn with theses variable definitions:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/clid-dnis/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
Script script = new Script("clid-dnis");
script.setVariables(variables);
```


We execute the turn:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/clid-dnis/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
VoiceXmlInputTurn inputTurn = DialogueUtils.doTurn(script, context);
```


To retrieve the result, we cast the result from [`getValue`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/input/VoiceXmlInputTurn.html#getValue()) into a `JsonObject`. The affected values for the variables can be obtained as property of this object:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/clid-dnis/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
JsonObject object = (JsonObject) inputTurn.getJsonValue();
String clid = object.getString("clid");
String dnis = object.getString("dnis");
context.getLogger().info("CLID: {}, DNIS: {}", clid, dnis);
```


Note that the CLID and DNIS obtained this way are URI. If you have a SIP IVR platform integrated with the PSTN, you are likely to get SIP URI (e.g. `sip:+15145551234@proxy.example.com`) so you probably need to do some parsing in order to extract the numeric value of the SIP URI.

---------------------------

#### Running this example
You can [download](https://github.com/nuecho/rivr-cookbook/archive/clid-dnis.zip) or [browse](https://github.com/nuecho/rivr-cookbook/tree/clid-dnis) the complete code for this example at GitHub.This is a complete working application that you can build and run for yourself.

You can also clone the Rivr Cookbook repository and checkout this example:

`git clone -b clid-dnis git@github.com:nuecho/rivr-cookbook.git`

Then, to build and run it:

`cd rivr-cookbook`

`./gradlew jettyRun`

The VoiceXML dialogue should be available at 
[http://localhost:8080/rivr-cookbook/dialogue](http://localhost:8080/rivr-cookbook/dialogue)

To stop the application, press Control-C in the console.

