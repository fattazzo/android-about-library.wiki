
![section image](images/about_this_app_section.png)

This section display all information about your app:

* **Icon**
* **Title**
* **Buttons**

The application must be contained in the project list of the data source and configured in this way:

```java
val aboutView = AboutView(this).withAppId("YOUR APP ID")
```

Android tips:
For semplify you can use the application package as app id ad configure this section in this way in your activity:

```java
class AboutActivity : Activity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        val aboutView = AboutView(this)
                // others settings...
                .withAppId(this.applicationContext.packageName)

        setContentView(aboutView.create())
    }
}
```
