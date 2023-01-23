## Prerequisites

First make sure you have integrated Extended Bogeys if you haven't already you can find instructions <a href="https://github.com/Rabbitminers/Extended-Bogeys/wiki/Depending-On-Extended-Bogeys">Here</a> aswell as Create and its requirements which you can find instructions for <a href="https://github.com/Creators-of-Create/Create/wiki/Depending-on-Create">Here</a>

## Demos / Examples
An example custom bogeys added in the base mod can be found <a>Here</a> giving a basic overview of how custom Styles are added as well as this Java Docs are provided within the interface explaining their functionality 

## Setup
Create a class implementing the `IBogeyStyle` interface provided by Extended Bogeys this provides common methods for rendering and other functionality. As a demonstration here is an example class implementing the `IBogeyStyle` interface and supplying a custom name for the style:

``` java
public class ExampleBogeyStyle implements IBogeyStyle {
    @Override
    public String getStyleName() {
        // It is recommended to use translation keys to allow for localisation of your bogey names, this is detailed in the tips page
        return "Example Style";
    }

    /* your code goes here */
}
```
From here you can implement different methods from `IBogeyStyle` to customise your new style. Different methods are provided for rendering in world (When the bogey is placed), in a Contraption (When the bogey is in a train) and in the selection GUI.

## Custom Properties

#### Setting a maximum speed limit

This is a configurable setting which can be enabled within the in-game config. To set a maximum speed for your bogey style override the `getMaximumSpeed` method and replace the return value in blocks/second (**Please be warned** that very high values can create lag and cause rendering issues so use with caution), the default value is **28**, the new value can both exceed and reduce the default value for example using our previous demo:

``` java
public class ExampleBogeyStyle implements IBogeyStyle {
    @Override
    public float getMaximumSpeed() {
        // This will reduce the maximum blocks per second to 12.5 blocks/second
        return 12.5f;
    }
    
    /* your code goes here */
}
```

#### Setting a minimum turn radius

This is a configurable setting which can be enabled within the in-game config designed for larger bogeys that may experience clipping when going round shorter turns, if the curve is to small the train will derail, the bogey with the shortest turn radius will take precedent for the rest of the train. To set a minimum turn radius for your bogey style override the `getMinimumTurnRadius` method and replace the return value, which by default is set to **0** with an radius **between** 1 and 128 angles above this are not currently possible, here is an example using our previous demo:
``` java
public class ExampleBogeyStyle implements IBogeyStyle {
    @Override
    public float getMinumumTurnRadius() {
        // This will reduce the minumimum curve length to 16 blocks
        return 16f;
    }
    
    /* your code goes here */
}
```

## Rendering
#### In World

TODO

#### In A Contraption

TODO

#### In A GUI

TODO