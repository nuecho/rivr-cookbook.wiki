

This example shows how to invoke a VoiceXML subdialogue as defined in the
[VoiceXML specification](http://www.w3.org/TR/voicexml20/#dml2.3.4).

The output turn required to invoke a subdialogue is a [`SubdialogueCall`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/output/SubdialogueCall.html). We pass the URL of the
subdialogue in the constructor:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/subdialogue-invocation/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
SubdialogueCall subdialogueCall = new SubdialogueCall("invoke-subdialogue", "subdialogue.vxml");
```


The HTTP request to get the subdialogue will use the POST method:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/subdialogue-invocation/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
subdialogueCall.setMethod(SubmitMethod.post);
```


The turn will be executed:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/subdialogue-invocation/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
VoiceXmlInputTurn inputTurn = DialogueUtils.doTurn(subdialogueCall, context);
```


The subdialogue return values will be placed in the `value` property of the [`InputTurn`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/core/channel/InputTurn.html). Let's assume here
that our dialogue returned multiple named values. This will be available in the dialogue as a `JsonObject`:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/subdialogue-invocation/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
if (inputTurn.getJsonValue() != null) {
    JsonObject subdialogueReturnValues = (JsonObject) inputTurn.getJsonValue();
```


Each property of the JSON object correspond to the return value:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/subdialogue-invocation/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
    for (Entry<String, JsonValue> returnValue : subdialogueReturnValues.entrySet()) {
        context.getLogger().info("Subdialogue return value:"
                                 + returnValue.getKey()
                                 + "="
                                 + returnValue.getValue());
    }

}
```


The sample comes with a sample VoiceXML subdialogue:

>    [_subdialogue.vxml_](https://github.com/nuecho/rivr-cookbook/blob/subdialogue-invocation/src/main/webapp/subdialogue.vxml):

```java
<?xml version="1.0" encoding="UTF-8"?>
<vxml version="2.1" xmlns="http://www.w3.org/2001/vxml">
  <form id="test">
    <field name="numberField" type="number">
      <prompt>Say a number</prompt>
    </field>
    <filled>
      <var name="number" expr="numberField" />
      <var name="status" expr="'success'" />
      <return namelist="number status" />
    </filled>
  </form>
</vxml>
```



---------------------------

#### Running this example
You can [download](https://github.com/nuecho/rivr-cookbook/archive/subdialogue-invocation.zip) or [browse](https://github.com/nuecho/rivr-cookbook/tree/subdialogue-invocation) the complete code for this example at GitHub.This is a complete working application that you can build and run for yourself.

You can also clone the Rivr Cookbook repository and checkout this example:

`git clone -b subdialogue-invocation git@github.com:nuecho/rivr-cookbook.git`

Then, to build and run it:

`cd rivr-cookbook`

`./gradlew jettyRun`

The VoiceXML dialogue should be available at 
[http://localhost:8080/rivr-cookbook/dialogue](http://localhost:8080/rivr-cookbook/dialogue)

To stop the application, press Control-C in the console.

