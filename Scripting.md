You don't need nothing to start. A simple event handler declaration would start with a keyword **on** followed by the name of some event to be handled and it's reference in the arguments.
```
on eventName(e) {
   ...
}
```
Anything public from the given event instance can be accessed through fields and methods like if you were coding in Java.
```
e.thatMethod(1, "value");
```
Unlike Java, this _thing_ is dynamically typed and doesn't enable using concrete types for variables.
```
var foo = e.thatMethod(1, "value").field;
foo = 1;
```