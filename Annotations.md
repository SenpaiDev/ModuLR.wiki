Unfortunetly there is currently no black magic in java. So ModuLR uses the next best thing annotations!
To add your own feature youll need an annotation for it heres how to add one:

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