````You don't need nothing to start. A simple event handler declaration would start with a keyword **on** followed by the name of some event to be handled and it's reference in the arguments.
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
Use a syntax similar to Java, yet the engine is not advanced enough to process lambda functions or unary operators.
```
// Your custom event handler
on test(e) {
    var d = e.call(2) ^ 4;
    e.self().log.info(d);

    var bool = (false && 1 == 2) || false || (1 + 2 == 3);
    e.log.info(bool);

    // While-loop
    var i = 0;
    while (i < 2) {
        i = i + 1;
        e.log.info(i);
    }

    // For-loop
    for (int j = 1; j <= 2; j = j + 1) {
        e.log.info(j);
    }

    if (!true) e.log.info("true");
    else e.log.info("false");
}
```
To let the engine handle your events simply pass them to a ScriptManager instance.
```
**public class** Bootstrap {

    public static void main(String[] args) throws IOException {
        Kvadratik kvad = new Tester();
        ScriptManager scriptMan = new ScriptManager(kvad);
        scriptMan.loadScripts();

        Object event = new Object() {

            public Logger log = new Logger();

            public int call(int a) {
                return a;
            }

            public Object self() {
                return this;
            }

        };

        scriptMan.fireEvent("test", event);
    }

}

class Tester implements Kvadratik {

    AssetsProvider assets = new AssetsProvider();

    @Override
    public AssetsProvider getAssetsProvider() {
        return assets;
    }

}
```