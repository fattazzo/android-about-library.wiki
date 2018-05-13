
![section image](images/author_section.png)

This section display all information of ```Author``` class:
* **Name**
* **Image**
* **Contacts and socials**

and can be shown or hidden in this way
```java
val aboutView = AboutView(this)
        // others settings...
        .withAuthorBox(true) // or false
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
