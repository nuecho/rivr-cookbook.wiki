

This example is very similar to [[Collecting DTMF]].  Here, we will allow the user to type the number while the prompt is being played.  This behaviour is also known as _barge-in_.

In order to do that, we use a diffent signature of the `addPrompt` method.  We use the one where you can specify a `DtmfRecognitionConfiguration`:

>    [_Dialogue.java_](https://github.com/nuecho/rivr-cookbook/blob/barge-in-dtmf-interaction/src/main/java/com/nuecho/rivr/cookbook/dialogue/Dialogue.java):

```java
InteractionTurn interactionTurn = builder.addPrompt(dtmfRecognitionConfiguration,
                                                    new SynthesisText("Type a number."))
                                         .build(dtmfRecognitionConfiguration, TimeValue.seconds(5));
```


The `DtmfRecognitionConfiguration` object is used twice in this statement.  It is important to understand why:

1. The fact that we specify a `DtmfRecognitionConfiguration` _in the `addPrompt()` method_ indicates that the user can perform input _while the prompt is playing_.
2. The fact that we specify a `DtmfRecognitionConfiguration` _in the `build()` method_ indicates that the user can also perform input _after the prompts are played_.


---------------------------

#### Running this example
You can [download](https://github.com/nuecho/rivr-cookbook/archive/barge-in-dtmf-interaction.zip) or [browse](https://github.com/nuecho/rivr-cookbook/tree/barge-in-dtmf-interaction) the complete code for this example at GitHub.This is a complete working application that you can build and run for yourself.

You can also clone the Rivr Cookbook repository and checkout this example:

`git clone -b barge-in-dtmf-interaction git@github.com:nuecho/rivr-cookbook.git`

Then, to build and run it:

`cd rivr-cookbook`

`./gradlew jettyRun`

The VoiceXML dialogue should be available at 
[http://localhost:8080/rivr-cookbook/dialogue](http://localhost:8080/rivr-cookbook/dialogue)

To stop the application, press Control-C in the console.

