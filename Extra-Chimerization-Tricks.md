Chimeras are primarily useful for swapping individual functions out of Android activities because it's somewhat more difficult to factor functions out of those classes than out of plain Java classes. However, they are more versatile than previously described.

## Plain Java chimeras

It does not matter to eMPire how the chimera JAR was compiled. eMPire just operates on the class file inside it. Chimerization will work perfectly fine on a standard Java class compiled from a normal IntelliJ Java project.

## Refactored methods

The method to take from the student version of the class is identified only by its name, not signature. You can therefore have students refactor a chimerized method and change its parameter types. For example, an `addLine` function might initially take four `double` coordinates but later be refactored to take two `LatLng`s. Your provided class, however, was compiled expecting a certain signature in your calls to the student's method, so if the signature is changed during chimerization, method call instructions&mdash;which specify the full method signature&mdash;to it from the provided methods will fail with a `NoSuchMethodError`. To work with either of two possible signatures, your provided code must use *[reflection](https://docs.oracle.com/javase/tutorial/reflect/index.html)* to invoke the student method. So rather than calling the student method directly, you might have a reflective wrapper function to detect the signature present at runtime and translate parameters appropriately:

```java
private void addLineReflective(LatLng start, LatLng end) {
    try {
        try {
            // Look for a method that takes four doubles
            Method addLine = getClass().getDeclaredMethod("addLine", double.class, double.class, double.class, double.class);
            addLine.invoke(this, start.latitude, start.longitude, end.latitude, end.longitude);
        } catch (NoSuchMethodException e1) {
            // The four-doubles version isn't there, look for a method that takes two LatLngs
            try {
                Method addLine = getClass().getDeclaredMethod("addLine", LatLng.class, LatLng.class);
                addLine.invoke(this, start, end);
            } catch (NoSuchMethodException e2) {
                // That signature wasn't there either
                throw new RuntimeException("No known addLine signature found", e2);
            }
        }
    } catch (IllegalAccessException e) {
        throw new RuntimeException("Couldn't access addLine", e);
    } catch (InvocationTargetException e) {
        throw new RuntimeException("addLine crashed, see details in 'caused by' below", e.getCause());
    }
}
```

## Reverse chimerization

The chimerization process will only replace the method of the one specified name with the student's version, but it will also take all student methods and fields whose signatures do not conflict with those of any provided members. You can therefore create chimeras that preserve all student methods except one you want to provide by creating a class containing only that one method and setting the method in the `chimera` directive to any student method's name. Watch out for default constructors&mdash;if the student's zero-argument constructor is important, give your class a private constructor with some other signature to avoid clobbering the student's. You may need to use reflection to call student methods of the chimeric class without defining them yourself.

## Camouflage

