This appendix doesn't have any information specific to eMPire, but it's useful for large Android assignments. If you're asking students to create Android views that the test suites will manipulate, expressions like `R.id.someView` will not compile until `someView` actually exists in some layout. If there are other new members like plain Java classes expected to be added newly in the same checkpoint, students could have a lot of work to do to get the test suites compiling before they can actually implement stuff.

It would be more convenient for the students if test suites instead looked up view IDs dynamically. That way, if a view is missing, there will be a runtime error (maybe affecting only one or two tests) rather than a compilation error that prevents the entire test suite from running. Android allows getting resource values by string names instead of statically with `R`. You can use this helper class:

```java
package com.example.mp;

import androidx.annotation.IdRes;
import androidx.test.core.app.ApplicationProvider;

import org.junit.Assert;

final class IdLookup {

    private IdLookup() { }

    @IdRes
    static int request(String name) {
        return ApplicationProvider.getApplicationContext().getResources().getIdentifier(name,
                "id", "com.example.mp");
    }

    @IdRes
    static int require(String name) {
        int id = request(name);
        Assert.assertNotEquals("There is no control with ID '" + name + "'", 0, id);
        return id;
    }

}
```

You will need to change the third parameter in the `getIdentifier` call to your app's package. These functions return integers that can be used in place of `R.id` constants. `request` gets an ID value or zero if that ID doesn't exist; `require` does the same but throws with a helpful error message if the ID doesn't exist.

For example, our first UI test from Chapter 3 could be written as:

```java
@Test
public void initialMultiply_isShown() {
    MainActivity activity = Robolectric.buildActivity(MainActivity.class).create().start().resume().get();
    ((EditText) activity.findViewById(IdLookup.require("aReal"))).setText("8");
    ((EditText) activity.findViewById(IdLookup.require("aImaginary"))).setText("0");
    ((EditText) activity.findViewById(IdLookup.require("bReal"))).setText("-3");
    ((EditText) activity.findViewById(IdLookup.require("bImaginary"))).setText("0");
    activity.findViewById(IdLookup.require("accumulate")).performClick();
    TextView results = activity.findViewById(IdLookup.require("accumulator"));
    assertEquals("-24 + 0i", results.getText().toString());
}
```

If you're going to use an ID in multiple places throughout a test function, you might want to store the retrieved ID in a local variable to avoid typos:

```java
@IdRes int rIdAReal = IdLookup.require("aReal");
// some time later...
((EditText) activity.findViewById(rIdAReal)).setText("8");
```