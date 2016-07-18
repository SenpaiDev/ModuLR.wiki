Want to add even more features to this library but dont feel like forking and recompiling? well dont worry we tourgh of your lazy ass!


First lets make your annotation.
Make a new @interface in a new class file like this.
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
``` you get the idea^


Now lets add the annotation and our costum handler.
```java
ModuleHandler YourHandler = new ModuleHandler("Package");
YourHandler.addAnnotation(myannotation.class, new myhandler()
```