Ideally you would design your Machine Project so that classes can be cleanly swapped out independently of each other. In some cases, though, you might end up wanting your students to work on an activity and then adjust it again in a later checkpoint.

## Revisited activity

We're going to expand Checkpoint 1 to involve an activity where the user can evaluate the [golden polynomial](https://en.wikipedia.org/wiki/Golden_ratio#Minimal_polynomial) at a given complex number. Create a new Empty Activity called `QuadraticActivity`. Give it some UI:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    tools:context=".QuadraticActivity">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

        <EditText
            android:id="@+id/xReal"
            android:layout_width="100dp"
            android:layout_height="wrap_content"
            android:ems="10"
            android:inputType="numberSigned" />

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="+" />

        <EditText
            android:id="@+id/xImaginary"
            android:layout_width="100dp"
            android:layout_height="wrap_content"
            android:ems="10"
            android:inputType="numberSigned" />

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="i" />

        <Button
            android:id="@+id/evaluate"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:text="Evaluate" />
    </LinearLayout>

    <TextView
        android:id="@+id/polynomialResult"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="No result yet" />
</LinearLayout>
```

Suppose we provided this code to the student at the beginning of the MP:

```java
package com.example.mp;

import androidx.appcompat.app.AppCompatActivity;

import android.os.Bundle;
import android.widget.TextView;

import com.example.mp.logic.ComplexNumber;

public class QuadraticActivity extends AppCompatActivity {

    private TextView polynomialResultLabel;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_quadratic);

        polynomialResultLabel = findViewById(R.id.polynomialResult);
        findViewById(R.id.evaluate).setOnClickListener(unused -> onEvaluateClicked());
    }
    
    private void onEvaluateClicked() {
        // TODO!
    }

    private void displayResult(ComplexNumber number) {
        polynomialResultLabel.setText(number.getReal() + " + " + number.getImaginary() + "i");
    }

}
```

Feel free to add a button to `WelcomeActivity` if you want to be able to interact with this new activity.

Let's write a test in `Checkpoint1Test` for the button:

```java
package com.example.mp;

import android.widget.EditText;
import android.widget.TextView;

import com.example.mp.logic.ComplexNumber;
import com.example.mp.logic.ComplexPolynomial;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.robolectric.Robolectric;
import org.robolectric.RobolectricTestRunner;
import org.robolectric.annotation.Config;

import static org.junit.Assert.*;

@RunWith(RobolectricTestRunner.class)
@Config(sdk = 28)
public class Checkpoint1Test {
    // existing tests omitted for brevity
    @Test
    public void evaluateButton_works() {
        QuadraticActivity activity = Robolectric.buildActivity(QuadraticActivity.class).create().start().resume().get();
        ((EditText) activity.findViewById(R.id.xReal)).setText("0");
        ((EditText) activity.findViewById(R.id.xImaginary)).setText("0");
        activity.findViewById(R.id.evaluate).performClick();
        TextView results = activity.findViewById(R.id.polynomialResult);
        assertEquals("-1 + 0i", results.getText().toString());
    }
}
```

This fails because the button does nothing. Suppose that the student never gets around to making `QuadraticActivity` work during Checkpoint 1, but we release a new Checkpoint 2 in which we expect the `polynomialResult` label's text to turn red when the result's real part is negative and green when it's positive. Let's write some tests:

```java
package com.example.mp;

import android.graphics.Color;
import android.widget.EditText;
import android.widget.TextView;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.robolectric.Robolectric;
import org.robolectric.RobolectricTestRunner;
import org.robolectric.annotation.Config;

import static org.junit.Assert.assertEquals;

@RunWith(RobolectricTestRunner.class)
@Config(sdk = 28)
public class Checkpoint2Test {
    private TextView getResultLabel(String realInput, String imaginaryInput) {
        QuadraticActivity activity = Robolectric.buildActivity(QuadraticActivity.class).create().start().resume().get();
        ((EditText) activity.findViewById(R.id.xReal)).setText(realInput);
        ((EditText) activity.findViewById(R.id.xImaginary)).setText(imaginaryInput);
        activity.findViewById(R.id.evaluate).performClick();
        return activity.findViewById(R.id.polynomialResult);
    }
    @Test
    public void positiveResult_shouldBeGreen() {
        TextView results = getResultLabel("3", "1");
        assertEquals(Color.GREEN, results.getCurrentTextColor());
    }
    @Test
    public void negativeResult_shouldBeRed() {
        TextView results = getResultLabel("0", "0");
        assertEquals(Color.RED, results.getCurrentTextColor());
    }
}
```

These both fail. The student won't be able to make that functionality work until their activity can evaluate the polynomial, so they have to complete that part of Checkpoint 1 before they can work on this part of Checkpoint 2. We would like it to be possible to get credit for updating the `displayResult` function without having finished the rest of the activity.

## Chimera project

Providing `QuadraticActivity` as an AAR would not help this student because our provided version would clobber their entire activity class. Instead, we want to fuse the student's `displayResult` function with our version of the rest of the activity. Such fusion classes are called *chimeras*.

Create a new Android Studio project from the No Activity template, name it "Quadratic Chimera", and set its package to `com.example.mp.provided.quadratic`. Remove the `<application>` attributes from the manifest and delete all the resources like when creating a provided AAR. Adjust the app `build.gradle` like before to turn the project into an Android library.

Chimeras are added to the student project differently than provided AARs. The provided class that will be fused with the student's method must be packaged into a JAR, not an AAR. But Android resources can only be added to a project by an AAR, so if a chimera is to be accompanied by Android resources, we need to create two artifacts: a JAR with only the provided class and an AAR without the provided class. (Technically we don't really need to provide any Android resources for this specific purpose&mdash;the student version of the activity layout resource could be found at runtime with `getIdentifier`&mdash;but it's a good demonstration.) Fortunately Android Gradle can help us separate items into *source sets* associated with different [*build variants*](https://developer.android.com/studio/build/build-variants). Here's our library's final `build.gradle` file:

```groovy
apply plugin: 'com.android.library'

android {
    compileSdkVersion 29
    buildToolsVersion "29.0.3"

    defaultConfig {
        minSdkVersion 24
        targetSdkVersion 29
        versionCode 1
        versionName "1.0"
    }

    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }

    compileOptions {
        sourceCompatibility = '8'
        targetCompatibility = '8'
    }

    flavorDimensions 'component'
    productFlavors {
        resx {}
        chimera {}
    }

}

dependencies {
    compileOnly fileTree(dir: 'libs', include: ['*.jar'])
    compileOnly 'androidx.appcompat:appcompat:1.1.0'
}
```

We declare two *flavors*, each of which will get its own set of build tasks. Either source set can refer to items in the standard `main` source set, but not vice versa. They can also both use dependencies, speaking of which, you need to add both `arithmetic.jar` and `polynomial.jar` to the `libs` folder so our activity code can compile.

In the `main` source set's `res` folder, create a `layout` folder, copy-paste our `activity_quadratic.xml` file into it, and rename that XML file `qc_activity_quadratic.xml` to avoid collisions with the student version. Let's make the button's background color an intense `#0000FF` so we can tell that our provided layout is being used.

Now we need to create a class that will only be included in the chimera JAR. Create a new folder called `chimera` directly inside `src`. This corresponds to the flavor we created in `build.gradle`. Inside it, create a folder called `java`, which should turn blue to indicate that Android Studio recognized it as a Java source set. Create our `com.example.mp` package inside that. Like when providing AARs, create a Java class (though not with an activity template this time!) called `QuadraticActivity` to provide the parts of the activity from Checkpoint 1:

```java
package com.example.mp;

import androidx.appcompat.app.AppCompatActivity;

import android.os.Bundle;
import android.widget.EditText;
import android.widget.TextView;

import com.example.mp.logic.ComplexNumber;
import com.example.mp.logic.ComplexPolynomial;
import com.example.mp.provided.quadratic.R;

public class QuadraticActivity extends AppCompatActivity {

    private TextView polynomialResultLabel;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.qc_activity_quadratic);

        polynomialResultLabel = findViewById(R.id.polynomialResult);
        findViewById(R.id.evaluate).setOnClickListener(unused -> onEvaluateClicked());
    }

    private void onEvaluateClicked() {
        ComplexPolynomial goldenPolynomial = new ComplexPolynomial(
            new ComplexNumber(-1, 0),
            new ComplexNumber(-1, 0),
            new ComplexNumber(1, 0)
        );
        EditText xReal = findViewById(R.id.xReal);
        EditText xImaginary = findViewById(R.id.xImaginary);
        ComplexNumber x = new ComplexNumber(
            Integer.parseInt(xReal.getText().toString()),
            Integer.parseInt(xImaginary.getText().toString()
        ));
        displayResult(goldenPolynomial.evaluate(x));
    }

    private void displayResult(ComplexNumber number) {
        polynomialResultLabel.setText(number.getReal() + " + " + number.getImaginary() + "i");
    }

}
```

Notice that the `displayResult` implementation is still the version we initially gave to students, not the finished Checkpoint 2 version. It will be swapped out during chimerization with the student's version.

## Registering chimeras

To compile a JAR (not an AAR!) for our chimera, run the `createFullJarChimeraDebug` Gradle task in the "other" category of app tasks. This task compiles code from our `chimera` source set, producing a JAR named `full.jar` in `app/build/intermediates/full_jar/chimeraDebug`. Copy-paste that into the Machine Project's `provided` folder, renaming it `chimera-quadratic.jar` along the way. To compile an AAR containing our layout resource but not the chimera class, run the `assembleResxDebug` task, also from the "other" category. We never created any code files in a `resx` source set, so all this variant gets is resources. Its output is `app-resx-debug.aar` in `app/build/outputs/aar`. Copy-paste that into the `provided` folder, renaming it `quadraticui.aar`.

In the eMPire Gradle configuration, create a new segment. Provide the AAR with `addAars` like before. To register a chimera, use the `chimera` directive, specifying the source JAR, the class name relative to the `excludedSrcPath`, and the name of the method to take from the student version.

```kotlin
register("quadratic") {
    addAars("quadraticui")
    chimera("chimera-quadratic.jar", "QuadraticActivity", "displayResult")
}
```

Register a new checkpoint to provide this chimera in addition to the previous components:

```kotlin
register("2") {
    segments("arithmetic", "accumulator", "welcome", "polynomial", "quadratic")
}
```

Try setting the student YAML file to use provided components for Checkpoint 2. Run `Checkpoint1Test`. All three tests pass! If you run the app in the emulator, you'll see that the Evaluate button is extremely blue, showing that the layout from the latest AAR is being used. If you run `Checkpoint2Test`, you'll see that its two tests still fail: the incomplete `displayResult` implementation is running. Now without filling in `onEvaluateClicked`, finish implementing `displayResult` in the student code:

```java
private void displayResult(ComplexNumber number) {
    polynomialResultLabel.setText(number.getReal() + " + " + number.getImaginary() + "i");
    if (number.getReal() > 0) {
        polynomialResultLabel.setTextColor(Color.GREEN);
    } else {
        polynomialResultLabel.setTextColor(Color.RED);
    }
}
```

Run `Checkpoint2Test` again. The tests pass! Our version of `onEvaluateClicked` called the student's version of `displayResult`.

If you were writing provided components for Checkpoint 2, you would want to create an AAR containing a fully complete `QuadraticActivity` and its UI, then add that with the normal `addAars` directive. Segments with chimeras should only be applied during the checkpoint that students are making the second round of changes to the component.

In addition to the method of the name you specify in the `chimera` directive, the chimerization process takes all methods and fields from the student class with names not used by the provided version. So the student's `onCreate` and `onEvaluateClicked` function here were clobbered, but if they had added helper functions, those would have been kept. Preserved student methods will see the provided methods' changes to fields as long as those fields have the same name in both versions like our `polynomialResultLabel` does here. (If those fields are private, obfuscators will probably mangle their name by default. Shared fields from code given to the student should be preserved, e.g. with the [`@Keep`](https://developer.android.com/reference/androidx/annotation/Keep) annotation from AndroidX.) No inner classes of the student class will be preserved.

There are a few other tricks you can play with chimeras described in Appendix C. However, you should try to keep chimerized methods themselves as simple as possible. Again, it is ideal to design the project so that most parts can be cleanly swapped out.

This concludes the commonly useful features of eMPire. Have fun designing your Machine Project!