Want to add even more features to this library but dont feel like forking and recompiling? well dont worry we tourgh of your lazy ass!


First lets make your annotation.
Make a new @interface, heres an exmaple (Its worth mentioning that they dont REQUIRE to be in their own file but this is recommended)
```java
package mywesomeproject.Myannotations;

@Retention(RetentionPolicy.RUNTIME)
public @interface myamazingannotation {
  
}
```
if you want some more features / declarations for your annotation just add them like any other @interface!
```java
public @interface myamazingannotation {
  String firstname();
  Accounttype accounttype() default nonpremium;
}
public enum Accounttype{
  Premium,
  nonpremium
}
``` 
Now we need a handler for our fancy new annotation (or we could use an existing one) Look in _ModuLR.Handlers_ for our prebuilt handlers



Now lets add the annotation and our costum handler.
```java
ModuleHandler YourHandler = new ModuleHandler("Package");
YourHandler.addAnnotation(myannotation.class, new myhandler()
```