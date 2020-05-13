In the first chapter, we set up our Android Studio project with two checkpoints' test suites and example student work. The student's `ComplexNumber` implementation is partially incorrect, breaking `ComplexPolynomial`'s `evaluate` function. Ideally students would be able to recover from failure to complete one checkpoint on time. eMPire allows us to provide compiled components so later checkpoints can be worked on before earlier ones are fully working.

## `ComplexNumber` provided component

We're going to need a new project for each provided component. While I like to keep all of these in different subdirectories of one big "components" Git repository, they should be separate Gradle projects because Android and plain-Java subprojects are not supported in the same overall project, according to Android Studio. Open any recent version of IntelliJ&mdash;Android Studio might work as well, but it's nice to be able to clearly identify which window is which project&mdash;and create a new project. (However, note that you will probably need to install a JDK yourself if using IntelliJ.) Go to the Gradle section and check Java. Let's name this first project `arithmetic`. The artifact coordinates don't matter since we're not publishing to any artifact repository. After the project is created and synced with Gradle, sources folders will appear in the Project pane.

Depending on the JDK version you have installed, the compiled Java class files produced from this project may target a version of Java too new for Android. The project's `build.gradle` file should have opened after the project was created; if not, open it now. Add this block at the very end to make the compiler target Java 8:

```kotlin
tasks.compileJava {
    sourceCompatibility = "8"
    targetCompatibility = "8"
}
```

A Gradle elephant icon will materialize near the upper right. Press that to reimport the Gradle project. If no such icon appears, open the Gradle pane on the right and press the circular arrows icon.

In this project, we're going to provide a correct and complete version of `ComplexNumber` that can replace an incomplete/incorrect/missing student version. Provided classes must have exactly the same qualified names and accessible members as the student classes they replace. Create our `com.example.mp.logic` package inside the `java` folder in the main source set. Like we did in the Android Studio project, create a `ComplexNumber` Java class therein, except with a correct implementation this time:

```java
package com.example.mp.logic;

@SuppressWarnings("unused")
public class ComplexNumber {
    private final int realPart;
    private final int imaginaryPart;
    public ComplexNumber(int setReal, int setImaginary) {
        realPart = setReal;
        imaginaryPart = setImaginary;
    }
    public int getReal() {
        return realPart;
    }
    public int getImaginary() {
        return imaginaryPart;
    }
    public ComplexNumber plus(ComplexNumber other) {
        return new ComplexNumber(realPart + other.realPart, imaginaryPart + other.imaginaryPart);
    }
    public ComplexNumber times(ComplexNumber other) {
        int newReal = realPart * other.realPart - imaginaryPart * other.imaginaryPart;
        int newImaginary = realPart * other.imaginaryPart + imaginaryPart * other.realPart;
        return new ComplexNumber(newReal, newImaginary);
    }
}
```

I've changed the names of the private instance variables to demonstrate that only the members of the class visible to other code have to keep their signatures the same. Since provided components are written in isolation, the IDE will complain about everything being unused; the `@SuppressWarnings("unused")` silences that.

Now that we've written a provided component, we need to compile it into a JAR. Open the Gradle pane on the right, expand the project, then expand the Tasks folder. You will see several categories of tasks applicable to plain Java projects. Under `build`, double-click `jar` to run the Gradle task that builds a JAR. A `build` folder will appear in the Project pane. Inside it, expand `libs`, in which you'll find a JAR file whose name starts with `arithmetic`. Copy that file to your clipboard&mdash;it's the provided component.

## Registering provided components

Switch back to Android Studio. eMPire looks for provided components in a folder called `provided` inside the app module, so create that. Paste the JAR file inside it, renamed to just `arithmetic.jar` for simplicity.

Note that before distributing a real Machine Project, you would want to obfuscate the provided components. It is very easy to decompile Java archives to get readable, albeit not original, source code. Android Studio even helps the user do that in some circumstances.

For the appropriate parts of the project to be reexamined after the student changes the YAML file, eMPire needs to know what compilation tasks are responsible for compiling student code. The `studentCompileTasks` directive goes directly inside the `eMPire` block and will usually be:

    studentCompileTasks("compileDebugJavaWithJavac", "compileReleaseJavaWithJavac")

We want to provide this Checkpoint 0 component when the student is working on Checkpoint 1. Every eMPire checkpoint can be associated with any number of *segments*. A segment is a collection of *directives* that manipulate the build process, usually to provide a specific feature, which may or may not comprise the entire functionality of one checkpoint. Segments are registered inside a `segments` block inside the `eMPire` block. Inside a segment `register` block, you can use the `addJars` directive to add one or more JAR files as provided components, making their classes available to the project. This is analogous to adding a Gradle dependency normally&mdash;it's just done by eMPire dynamically based on the current student configuration rather than directly in the buildscript. But unlike normal dependencies, the student will probably have code for a class of the same name. To make sure the right version is used at runtime, we want to exclude the student's version from compilation. This is what the `removeClasses` directive is for. Every segment that adds provided libraries should also have a `removeClasses` directive to exclude the student's version of the classes provided in those components. So our `segments` block so far looks like:

```kotlin
segments {
    register("arithmetic") {
        addJars("arithmetic")
        removeClasses("logic/ComplexNumber")
    }
}
```

The strings passed to `addJars` are JAR filenames without the `.jar` extension. Those passed to `removeClasses` are file/class names relative to the `excludedSrcPath`. The specified classes and their inner classes will be excluded from compilation. If a segment only provides one library, it's common to name it the same as that library, but this is not required.

To actually make this segment used, we need a `segments` call inside Checkpoint 1's `register` block. That specifies the name of enabled segments, as passed to `register` inside the `segments` block. For ease of experimentation I'm going to remove opportunistic compilation limitation. (In general I recommend against enabling opportunistic compilation in the version of the buildscript given to students because the IDEA test runner is not on board with test classes mysteriously going missing.) So the `checkpoints` block now looks like:

```kotlin
checkpoints {
    register("0") {
        segments() // not necessary but makes things look symmetrical
    }
    register("1") {
        segments("arithmetic")
    }
}
```

Let's try it! In `grade.yaml`, set `checkpoint` to 1 and `useProvided` to true, then do a Gradle sync. Though it wouldn't make sense to award credit for a checkpoint whose functionality is provided, the test makes a clear demonstration, so let's run `Checkpoint0Test`. All tests pass! You can try adding print statements or even introducing compilation errors in `ComplexNumber` to show that the student version is not used at all.

For a more practical demonstration, run `Checkpoint1Test`. `evaluate_isCorrect` passes in the presence of a working `ComplexNumber`! The student can get credit for their good Checkpoint 1 work even though they didn't quite finish Checkpoint 0. Since `algebraicPlus` is actually broken, the `algebraicPlus_isCorrect` test here still crashes.

To confirm that eMPire only manipulates dependencies if the student asks for provided components, try switching `useProvided` back to false, syncing again, and running the tests. The two that only succeeded because of the provided `ComplexNumber` go back to failing.

## `ComplexPolynomial` provided component

Now let's create a component to provide `ComplexPolynomial`. Nothing depends on this yet, but we'll get to that in a later chapter, plus it's nice to have a "demo" checkpoint that provides all functionality so students can see how the app should work. Repeat the IntelliJ project creation drill, naming this project `polynomial`. Again create the `com.example.mp.logic` package in the main Java source set, then a `ComplexPolynomial` Java class with the correct code:

```java
package com.example.mp.logic;

import java.util.Arrays;

@SuppressWarnings("unused")
public class ComplexPolynomial {
    private final ComplexNumber[] coefficients;
    public ComplexPolynomial(ComplexNumber... setCoefficients) {
        coefficients = setCoefficients;
    }
    public ComplexNumber evaluate(ComplexNumber x) {
        ComplexNumber result = new ComplexNumber(0, 0);
        for (int power = 0; power < coefficients.length; power++) {
            ComplexNumber term = coefficients[power];
            for (int multiplications = 0; multiplications < power; multiplications++) {
                term = term.times(x);
            }
            result = result.plus(term);
        }
        return result;
    }
    public ComplexPolynomial algebraicPlus(ComplexPolynomial other) {
        ComplexNumber[] newCoefficients = new ComplexNumber[Math.max(coefficients.length, other.coefficients.length)];
        Arrays.fill(newCoefficients, new ComplexNumber(0, 0));
        for (int c = 0; c < newCoefficients.length; c++) {
            if (c < coefficients.length) {
                newCoefficients[c] = coefficients[c];
            }
            if (c < other.coefficients.length) {
                newCoefficients[c] = newCoefficients[c].plus(other.coefficients[c]);
            }
        }
        return new ComplexPolynomial(newCoefficients);
    }
}
```

You will immediately notice the sea of red errors: there is no `ComplexNumber` class in this project. It would work in this case to copy-paste `ComplexNumber` in as well as long as it was also ignored in student code with `removeClasses`, but I would like to show a more general technique that works for classes you can't fully replicate or want to mix-and-match independently. The class file that results from compiling a Java class contains the fully-qualified names of other classes and their members that it uses. The compiler made sure that those other classes were known at compile time. The class file does not, however, include any information about the implementation of those other classes. At runtime, the Java process (Java Virtual Machine, JVM) has to resolve other classes again. It doesn't know what class files were available at compile time; all it cares about is that a class with the requested name and members is available at runtime. That is, the dependencies that a class was compiled against don't have to be bundled with it&mdash;they will be found again at runtime. From this arises the notion of a *compile-only dependency*. We'll set up our `polynomial` project with a compile-only dependency on our `arithmetic` JAR so it will work with whatever `ComplexNumber` implementation is present at runtime. (For more discussion of when you need this kind of JAR dependency, see Appendix A.)

Since that class isn't in any published artifact, we will need to use a local JAR dependency. Create a `libs` folder in the root of this project and copy `arithmetic.jar` from the other component project into it. Whether to check these dependency JARs into version control is up to you. Personally I add a `.gitignore` file in `libs` with a comment specifying the names of the dependencies. To actually add the JAR as a dependency, go to the new project's `build.gradle` and replace the existing `dependencies` block (since we don't need any test dependencies) with:

```groovy
dependencies {
    compileOnly fileTree("libs")
}
```

After a Gradle sync/reimport, the compile errors will be gone. Build a new JAR through the Gradle pane like before. You can see in `build/classes/java/main/com/example/mp/logic` that a class file was only generated for `ComplexPolynomial`, not `ComplexNumber`. Copy the new JAR from `build/libs` into the Android Studio project's `provided` folder, renamed `polynomial.jar`. Register it as a new segment:

```kotlin
register("polynomial") {
    addJars("polynomial")
    removeClasses("logic/ComplexPolynomial")
}
```

And create a new checkpoint that uses both segments:

```kotlin
register("demo") {
    segments("arithmetic", "polynomial")
}
```

To try it out, edit `grade.yaml` to specify the new `demo` checkpoint and enable `useProvided`. After a Gradle sync, all tests will pass!

Just for fun, let's also demonstrate the ability to mix and match classes. Temporarily change the `demo` checkpoint registration to use only the `polynomial` segment. The multiplication test in `Checkpoint0Test` will fail again, as will `evaluate_isCorrect` in `Checkpoint1Test`, but `algebraicPlus_isCorrect` will pass thanks to the correct `ComplexPolynomial`! (I intentionally made that last test weak enough to pass with only real-real multiplication working since its goal is to test polynomial addition rather than complex-complex multiplication.)

To review, the eMPire Gradle configuration we have as of the end of this chapter is:

```kotlin
eMPire {
    studentConfig = rootProject.file("grade.yaml")
    excludedSrcPath = "com/example/mp"
    studentCompileTasks("compileDebugJavaWithJavac", "compileReleaseJavaWithJavac")
    opportunisticCompile {
        classes("Checkpoint0Test", "Checkpoint1Test")
        dependentTasks("testDebugUnitTest", "testReleaseUnitTest", "compileDebugUnitTestSources", "compileReleaseUnitTestSources")
        javaRoot = project.file("src/test/java")
        javacTasks("compileDebugUnitTestJavaWithJavac", "compileReleaseUnitTestJavaWithJavac")
    }
    segments {
        register("arithmetic") {
            addJars("arithmetic")
            removeClasses("logic/ComplexNumber")
        }
        register("polynomial") {
            addJars("polynomial")
            removeClasses("logic/ComplexPolynomial")
        }
    }
    checkpoints {
        register("0") {
            segments()
        }
        register("1") {
            segments("arithmetic")
        }
        register("demo") {
            segments("arithmetic", "polynomial")
        }
    }
}
```

In the next chapter, we'll get into Android components and how to provide them.