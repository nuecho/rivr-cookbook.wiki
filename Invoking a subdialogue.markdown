

This example shows how to invoke a VoiceXML subdialogue as defined in the
[VoiceXML specification](http://www.w3.org/TR/voicexml20/#dml2.3.4). 

The output turn required to invoke a subdialogue is a `SubdialogueCall`.  We pass the URL of the 
subdialogue in the constructor:

>    [Dialogue.java](http://gl.s.nuecho.com/rivr/cookbook/blob/subdialogue-invocation/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
SubdialogueCall subdialogueCall = new SubdialogueCall("invoke-subdialogue", "subdialogue.vxml");
```


The HTTP request to get the subdialogue will use the POST method:

>    [Dialogue.java](http://gl.s.nuecho.com/rivr/cookbook/blob/subdialogue-invocation/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
subdialogueCall.setMethod(SubmitMethod.post);
```


The turn will be executed:

>    [Dialogue.java](http://gl.s.nuecho.com/rivr/cookbook/blob/subdialogue-invocation/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
VoiceXmlInputTurn inputTurn = DialogueUtils.doTurn(subdialogueCall, context);
```


The subdialogue return values will be placed in the `value` property of the `InputTurn`.  Let's assume here
that our dialogue returned multiple named values. This will be available in the dialogue as a `JsonObject`:

>    [Dialogue.java](http://gl.s.nuecho.com/rivr/cookbook/blob/subdialogue-invocation/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
if (inputTurn.getJsonValue() != null) {
    JsonObject subdialogueReturnValues = (JsonObject) inputTurn.getJsonValue();
```


Each property of the JSON object correspond to the return value:

>    [Dialogue.java](http://gl.s.nuecho.com/rivr/cookbook/blob/subdialogue-invocation/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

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

>    [subdialogue.vxml](http://gl.s.nuecho.com/rivr/cookbook/blob/subdialogue-invocation/src/main/webapp/subdialogue.vxml):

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
You can [browse](http://gl.s.nuecho.com/rivr/cookbook/tree/subdialogue-invocation) the complete code for this example at GitHub.This is a complete working application that you can build and run for yourself.

You can also clone the Rivr Cookbook repository and checkout this example:

`git clone -b subdialogue-invocation git@gl.s.nuecho.com:rivr/cookbook.git`

Then, to build and run it:

`cd cookbook`

`./gradlew jettyRun`

The VoiceXML dialogue should be available at 
[http://localhost:8080/rivr-cookbook/dialogue](http://localhost:8080/rivr-cookbook/dialogue)

To stop the application, press Control-C in the console.

