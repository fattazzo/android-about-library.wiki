
![section image](images/about_this_app_section.png)

This section display all information about your app:

* **Icon**
* **Title** from configured language, see [[Internationalization]]
* **Buttons** for configured url

and can be shown or hidden in this way
```java
val aboutView = AboutView(this)
        // others settings...
        .withAppBox(true) // or false
```

The application must be contained in the project list of the data source and configured in this way:

```java
val aboutView = AboutView(this).withAppId("YOUR APP ID")
```

**Android tips:**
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

### Additional buttons

In addition to the standard buttons, additional custom buttons can be added easily. Here's how can add a button to view the application license:

```java
val licenseButton = AboutActionButton(this, View.OnClickListener {
            // Open license dialog
        })
        .withText(R.string.license)
        .withDrawableResId(R.drawable.license)
        .create()

val aboutView = AboutView(this)
        // others settings...
        .withAdditionalAppButton(listOf(licenseButton))

aboutView.create()
```

See [[Additional buttons]] page for more informations.
