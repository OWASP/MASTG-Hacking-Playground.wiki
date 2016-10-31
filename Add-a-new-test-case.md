1. Add a new blank activity and call it accordingly to the test case. For example "OMTG-DATAST-005: Test that keyboard cache is disabled for sensitive data" will become OMTG_DATAST_005_Keyboard_Cache.java.

2. In res/layout/ there is a new file created called content_<ClassName>.xml. In this file the layout and elements can be specified (textarea, input etc.).  

3. Put an new method into MyActivity.java:

```java
    public void OMTG_DATAST_00X_ClassName(View view) {
        Intent intent = new Intent(this, OMTG_DATAST_00X_ClassName.class);
        startActivity(intent);
    }
```

4. Add the test case content

5. Run the App and it should be deployed to your phone/emulator with the new test case.

6. Raise a ticket if you have problems. 