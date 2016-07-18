Want to add even more features to this library but dont feel like forking and recompiling? well dont worry we tourgh of your lazy ass!


Now lets add the annotation and our costum handler.
```java
ModuleHandler YourHandler = new ModuleHandler("Package");
YourHandler.addAnnotation(myannotation.class, new myhandler()
```