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

These both fail. The student won't be able to make that functionality work until their activity can evaluate the polynomial, so they have to complete that part of Checkpoint 1 before they can work on this part of Checkpoint 2.