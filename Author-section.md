
![section image](images/author_section.png)

This section display all information of ```Author``` class:
* **Name**
* **Image**
* **Contacts and socials**

and can be shown or hidden in this way
```java
val aboutViewBuilder = AboutViewBuilder()
        // others settings...
        .withAuthorBox(true) // default true
```

### Image profile

The profile image is generated with [Gravatar](https://it.gravatar.com) with the author's email.

### Supported contacts and socials

* Email
* Website
* GitHub
* Facebook
* Twitter
* Google+
* LinkedIn

### Additional buttons

Any ```AboutFab``` can be added as custom button with ```withAdditionalAuthorButtons```.

```java
val customButton = AboutFab(this)
          .withColor(R.color.green)
          .withDrawable(R.drawable.custom)
          .withUrl(MY_CUSTOM_URL)
          .create()

val aboutViewBuilder = AboutViewBuilder()
        // others settings...
        .withAdditionalAuthorButtons(listOf(licenseButton))

val aboutView = aboutViewBuilder.build(this)
```

See [[Additional buttons]] page for more informations.
