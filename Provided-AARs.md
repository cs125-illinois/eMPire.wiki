Previously we created some plain Java classes, wrote some tests for them, and created JARs to provide them for later checkpoints. Now let's create some Android UI for our Machine Project.

## Example activity

We're going to make an activity for a complex [multiplier-accumulator](https://en.wikipedia.org/wiki/Multiply%E2%80%93accumulate_operation). The user will need four numeric text editors, two for each of two complex numbers to multiply. There will also need to be a button to perform the multiply-add and a label to display the current accumulated value. In the Android Studio project, fill in the `activity_main` layout:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    tools:context=".MainActivity">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

        <EditText
            android:id="@+id/aReal"
            android:layout_width="100dp"
            android:layout_height="wrap_content"
            android:ems="10"
            android:inputType="numberSigned" />

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="+" />

        <EditText
            android:id="@+id/aImaginary"
            android:layout_width="100dp"
            android:layout_height="wrap_content"
            android:ems="10"
            android:inputType="numberSigned" />

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="i *" />
    </LinearLayout>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

        <EditText
            android:id="@+id/bReal"
            android:layout_width="100dp"
            android:layout_height="wrap_content"
            android:ems="10"
            android:inputType="numberSigned" />

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="+" />

        <EditText
            android:id="@+id/bImaginary"
            android:layout_width="100dp"
            android:layout_height="wrap_content"
            android:ems="10"
            android:inputType="numberSigned" />

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="i" />

        <Button
            android:id="@+id/accumulate"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Accumulate" />
    </LinearLayout>

    <TextView
        android:id="@+id/accumulator"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="0 + 0i" />
</LinearLayout>
```

And fill in `MainActivity` with a student attempt:

```java
package com.example.mp;

import androidx.appcompat.app.AppCompatActivity;

import android.os.Bundle;
import android.widget.EditText;
import android.widget.TextView;

import com.example.mp.logic.ComplexNumber;

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        EditText aReal = findViewById(R.id.aReal);
        EditText aImaginary = findViewById(R.id.aImaginary);
        EditText bReal = findViewById(R.id.bReal);
        EditText bImaginary = findViewById(R.id.bImaginary);
        TextView result = findViewById(R.id.accumulator);
        
        findViewById(R.id.accumulate).setOnClickListener(unused -> {
            ComplexNumber a = new ComplexNumber(
                Integer.parseInt(aReal.getText().toString()),
                Integer.parseInt(aImaginary.getText().toString()
            ));
            ComplexNumber b = new ComplexNumber(
                Integer.parseInt(bReal.getText().toString()),
                Integer.parseInt(bImaginary.getText().toString()
            ));
            ComplexNumber product = a.times(b);

            // Wrong! Doesn't actually accumulate
            result.setText(product.getReal() + " + " + product.getImaginary() + "i");
        });
    }

}
```

Rather than adding the multiplication result to any running total, this code just replaces the last result with the new product. Let's write some Robolectric tests to exercise the activity and discover that problem. Expand `Checkpoint0Test`:

```java
package com.example.mp;

import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;

import com.example.mp.logic.ComplexNumber;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.robolectric.Robolectric;
import org.robolectric.RobolectricTestRunner;
import org.robolectric.annotation.Config;

import static org.junit.Assert.*;

@RunWith(RobolectricTestRunner.class)
@Config(sdk = 28)
public class Checkpoint0Test {
    // the existing three tests elided for brevity
    @Test
    public void initialMultiply_isShown() {
        MainActivity activity = Robolectric.buildActivity(MainActivity.class).create().start().resume().get();
        ((EditText) activity.findViewById(R.id.aReal)).setText("8");
        ((EditText) activity.findViewById(R.id.aImaginary)).setText("0");
        ((EditText) activity.findViewById(R.id.bReal)).setText("-3");
        ((EditText) activity.findViewById(R.id.bImaginary)).setText("0");
        activity.findViewById(R.id.accumulate).performClick();
        TextView results = activity.findViewById(R.id.accumulator);
        assertEquals("-24 + 0i", results.getText().toString());
    }
    @Test
    public void subsequentMultiplies_accumulate() {
        MainActivity activity = Robolectric.buildActivity(MainActivity.class).create().start().resume().get();
        for (int i = 0; i < 2; i++) {
            ((EditText) activity.findViewById(R.id.aReal)).setText("2");
            ((EditText) activity.findViewById(R.id.aImaginary)).setText("0");
            ((EditText) activity.findViewById(R.id.bReal)).setText("3");
            ((EditText) activity.findViewById(R.id.bImaginary)).setText("0");
            activity.findViewById(R.id.accumulate).performClick();
        }
        TextView results = activity.findViewById(R.id.accumulator);
        assertEquals("12 + 0i", results.getText().toString());
    }
}
```

Run `Checkpoint0Test` and see that the new `initialMultiply_isShown` test passes (regardless of which components are provided&mdash;it's weak) but `subsequentMultiplies_accumulate` fails. You can observe the incorrect behavior in the emulator too.

## Providing Android activities

