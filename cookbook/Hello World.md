

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/hello-world/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
public class Dialogue implements VoiceXmlDialogue {

    @Override
    public VoiceXmlLastTurn run(VoiceXmlFirstTurn firstTurn, VoiceXmlDialogueContext context) throws Timeout,
            InterruptedException {

        VoiceXmlOutputTurn turn = new MessageTurn("message", new SynthesisText("Hello World!"));
        doTurn(context, turn);

        return new VoiceXmlExitTurn("exit");
    }
}
```



---------------------------

#### Running this example
You can [download](https://github.com/nuecho/rivr-cookbook/archive/hello-world.zip) or [browse](https://github.com/nuecho/rivr-cookbook/tree/hello-world) the complete code for this example at GitHub.This is a complete working application that you can build and run for yourself.

You can also clone the Rivr Cookbook repository and checkout this example:

`git clone -b hello-world git@github.com:nuecho/rivr-cookbook.git`

Then, to build and run it:

`cd rivr-cookbook`

`./gradlew jettyRun`

The VoiceXML dialogue should be available at 
[http://localhost:8080/rivr-cookbook/dialogue](http://localhost:8080/rivr-cookbook/dialogue)

To stop the application, press Control-C in the console.

