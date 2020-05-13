Now that we've seen how to replace an Android activity with a provided version, let's have the student create a new activity that should open on app startup.

## Welcome activity

In the main app project, create a new Empty Activity in the `com.example.mp` package called `WelcomeActivity`. Do not check the Launcher Activity box. We're not going to go too overboard with this activity; just throw around some views:

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".WelcomeActivity">

    <LinearLayout
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent">

        <TextView
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Math for unclear purposes" />

        <Button
            android:id="@+id/goAccumulate"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Let's Accumulate" />
    </LinearLayout>
</androidx.constraintlayout.widget.ConstraintLayout>
```

And fill in `onCreate` to make the button do something:

```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_welcome);
    
    findViewById(R.id.goAccumulate).setOnClickListener(
            unused -> startActivity(new Intent(this, MainActivity.class)));
}
```

Run the emulator and notice that the app still launches to the multiply-accumulate activity. You are welcome to write a [test to check the startup activity](https://gist.github.com/Fleex255/2ac10a5ca18702c2388ded9218e83933) or create a provided AAR for this activity if you like. But even if the provided Android library gives its version of the activity an `<intent-filter>` to make it the startup activity, the student's `MainActivity` might still also have an intent filter. We therefore need to provide a change to the manifest.

## Manifest editor JAR

When compiling an Android app, Android Gradle assembles a final manifest from the `AndroidManifest.xml` file in the main sources plus the manifests of Android library dependencies plus some information from the buildscript. eMPire allows you to register manifest editors that manipulate Android Gradle's final manifest XML before the app runs. You can write arbitrary Java code that will be loaded into the Gradle process and passed the XML document to do whatever you like with. To be clear, none of that code will run during testing, only at build time, so you can't call any app functions.

Create another new IntelliJ project called `welcome-manifest`. Again make sure to adjust the buildscript to target Java 8 for compatibility with all modern Gradle processes. I recommend against having any extra dependencies in manifest editors. If you do add dependencies, you'll either need to shade them into your JAR or stick to ones already available in the Gradle process, e.g. those [used by eMPire itself](https://gist.github.com/Fleex255/2ac10a5ca18702c2388ded9218e83933). Fortunately [`org.w3c.dom`](https://docs.oracle.com/javase/8/docs/api/org/w3c/dom/package-summary.html) is in the Java standard library and should be able to take care of all your XML processing needs.