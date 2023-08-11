# WORK IN PROGRESS, INFORMATION MIGHT BE WRONG OR INCOMPLETE
# Running Javascript files in worldpainter
Worldpainter allows to execute JS files during runtime from Toolbar > Tools > Run Script.
The JS script is loaded in when the user selects it, and searched for parameter definitions at the file start.
The parsed parameters are then offered as input fields to the user.
The user selects the values he likes and runs the script.
The selected values are provided to the scripts runtime environment as a dictionary calles "params".
if you defined a parameter like this:
```js
//script.param.maxSurface.type=integer
//script.param.maxSurface.description=maximum surface area of ponds
//script.param.maxSurface.optional=false
//script.param.maxSurface.default=500
```
you can access it during runtime like this:
```js
var maxSurface = params["maxSurface"]; //type number
print("max surface input:" + maxSurface);
```

your script is executed using js.eval and the interpreter can handle ecma 5.1 syntax.
This (java class)[https://github.com/Captain-Chaos/WorldPainter/blob/0bf805151b60658f8f7809a02cde380b7bbd028a/WorldPainter/WPGUI/src/main/java/org/pepsoft/worldpainter/tools/scripts/ScriptRunner.java] executes the script.
Please note, that the executing js environment is Nashorn (which is a JS interpreter for Java) and not node.js.  
This means common functions like console.log are not provided, as these are NodeJS specifics, not ECMA5.1
Nashorn provides some alternatives: print("hello world") instead of console.log("hello world") for example.

## Pre Provided functionality:
Worldpainter (WP) provides some JS objects to the running environment: params-array, dimension, world, ...?

## Java object in JS
Nashorn allows to interact with the worldpainter java application.
Java objects can be instantiated and used in the JS file and Java methods can be called:
```js
var annotationsLayer = org.pepsoft.worldpainter.layers.Annotations.INSTANCE;
print("layer type:"+ typeof(annotationsLayer)); //prints Java class name
dimension.setLayerValueAt(annotationsLayer, 10, 20, 10); //set purple(=annotation 10) at x=10,y=20
```
dimension is the Instance of the Worldpainter (Java class org.pepsoft.worldpainter.Dimension)[https://github.com/Captain-Chaos/WorldPainter/blob/master/WorldPainter/WPCore/src/main/java/org/pepsoft/worldpainter/Dimension.java]  
Its provided by default to the JS environment by the Worldpainter Script Runner.
We call its method public void setLayerValueAt(Layer layer, int x, int y, int value)
Note how we get a Java Instance of the Layer by finding an instance in the java application somewhere and using that:
org.pepsoft.worldpainter.layers.Annotations.INSTANCE
We can access all java things like that.
read this [Baeldung Nashorn Docu](https://www.baeldung.com/java-nashorn) for a more in depth look at the Nashorn environment.

### Scripting Context
Worldpainter supplies some functionality already in form of the (Scripting Context)[https://github.com/Captain-Chaos/WorldPainter/blob/0bf805151b60658f8f7809a02cde380b7bbd028a/WorldPainter/WPCore/src/main/java/org/pepsoft/worldpainter/tools/scripts/ScriptingContext.java#L39]
it provides pre-implemented operations such as loading worlds, creating filters, applying terrain and exporting worlds (and more)
(Scriping Context Examples)[https://www.worldpainter.net/trac/wiki/Scripting/API]
