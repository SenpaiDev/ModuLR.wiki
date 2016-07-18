Handlers are the bread and milk shake _(Hey im allowed to like milkshake right?)_ of ModuLR
#Making a new Handler
Now we need a handler for our fancy new annotation (or we could use an existing one) Look in _ModuLR.Handlers_ for our prebuilt handlers

```java
package Handlers;
import Backend.Handler;
//ok ok i lied this requiers an extending of handler SORRY!
public class ChangeValueHandler extends Handler {
 
}
```
When you call your handler for your annotation the Handle void is fierd there are three diffrent handle voids you can implement

For the basic implimentation of invoking a void or checkinv values ect
```java
    @Override
    public void Handle(Object clz) {
//handle your stuff here
    }
```

If you want to be able to do more then just invoke a void or check for a value ect then you can use String arguments
```java
    @Override
    public void Handle(Object clz, String[] args) {
     //Handle your stuff here
    }
```

If you want more then just stringarguments for your handler you can use a Settings object
```java
    @Override
    public void Handle(Object clz, Object Setting) {
    //handle your stuff here
    }
```

Now to impliment our handler to our annotation
```java
ModuleHandler YourHandler = new ModuleHandler("Package");
YourHandler.addAnnotation(myannotation.class, new myhandler()
```

