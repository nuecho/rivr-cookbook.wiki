

This example shows how to invoke a VoiceXML subdialogue which requires VoiceXML parameters (i.e.
uses `<param>` elements).

We proceed as with [[Invoking a subdialogue]] but we define some [`SubdialogueCall.Parameter`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/output/SubdialogueCall.Parameter.html) objects. Those
objects will be used to create the various `<param>` elements in the generated VoiceXML, so you can either
create them with a regular _value_ or with a JavaScript _expression_:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/subdialogue-invocation-voicexml-parameters/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
Parameter parameter1 = Parameter.createWithValue("parameter1", "string");
Parameter parameter2 = Parameter.createWithExpression("parameter2", "2+3");
Parameter parameter3 = Parameter.createWithExpression("parameter3", "'string'");
```


The [`createWithValue`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/output/SubdialogueCall.Parameter.html#createWithValue(java.lang.String,%20java.lang.String)) expects the parameter name and a string value. It will yield:

```xml
    <param name="parameter1" value="string" />
```

The [`createWithExpression`](http://nuecho.github.io/rivr/javadoc/com/nuecho/rivr/voicexml/turn/output/SubdialogueCall.Parameter.html#createWithExpression(java.lang.String,%20java.lang.String)) expects the parameter name and a JavaScript expression. The generated VoiceXML will be:

```xml
    <param name="parameter2" expr="2+3" />
    <param name="parameter3" expr="'string'" />
```

We set those parameters in the turn as _subdialogue parameters_:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/subdialogue-invocation-voicexml-parameters/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
subdialogueCall.setSubdialogueParameters(parameter1, parameter2, parameter3);
```



---------------------------

#### Running this example
You can [download](https://github.com/nuecho/rivr-cookbook/archive/subdialogue-invocation-voicexml-parameters.zip) or [browse](https://github.com/nuecho/rivr-cookbook/tree/subdialogue-invocation-voicexml-parameters) the complete code for this example at GitHub.This is a complete working application that you can build and run for yourself.

You can also clone the Rivr Cookbook repository and checkout this example:

`git clone -b subdialogue-invocation-voicexml-parameters git@github.com:nuecho/rivr-cookbook.git`

Then, to build and run it:

`cd rivr-cookbook`

`./gradlew jettyRun`

The VoiceXML dialogue should be available at 
[http://localhost:8080/rivr-cookbook/dialogue](http://localhost:8080/rivr-cookbook/dialogue)

To stop the application, press Control-C in the console.

