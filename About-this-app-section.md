
![section image](images/about_this_app_section.png)

This section display all information about your app:

* **Icon**
* **Image** If empty, default "blue wave" image is used
* **Title** from configured language, see [[Internationalization]]
* **Buttons** for configured url

and can be shown or hidden in this way
```java
val aboutViewBuilder = AboutViewBuilder()
        // others settings...
        .withAppBox(true) // default true
```

The application must be contained in the project list of the data source and configured in this way:

```java
val aboutViewBuilder = AboutViewBuilder().withAppId("YOUR APP ID")
```

**Android tips:**
For semplify you can use the application package as app id and configure this section in this way:

```java
val aboutViewBuilder = AboutViewBuilder()
          // others settings...
          .withAppId(this.applicationContext.packageName)
```

### Additional buttons

In addition to the standard buttons, additional custom buttons can be added easily. Here's how can add a button to view the application license:

```java
val licenseButton = AboutButtonBuilder()
            .withText(R.string.license)
            .withDrawable(R.drawable.license)
            .withAction(View.OnClickListener {
                // Open license dialog
            })

val aboutViewBuilder = AboutViewBuilder()
        // others settings...
        .withAdditionalAppButton(listOf(licenseButton))
```

See [[Additional buttons]] page for more informations.
