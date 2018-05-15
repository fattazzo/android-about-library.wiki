## Main configuration

The language in which all the information will be displayed can be configured in this way:
```java
val aboutView = AboutViewBuilder()
        // others settings...
        .withLang("it") // it for italian language
        .build(context)
```
The default language configured is "**default**", see the next section to understand how to use the language codes.

## Project configuration

Each project can contain a list of configurations, one for each language.

```
Project -> default
           it
           de
           es
           ...
```

Each language must be configured with ```I18n``` class which is composed of:

* **lang**: the [ISO 639-1 code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) language of project configuration.
  The "**default**" value can be used to indicate a configuration that is valid for all languages or as a fallback configuration if a language requested is not present.
* **title**: title of project
* **description**: description of project

### Example

Project A
* configuration1
  - lang = "default"
  - title = "Title default"
  - description = "Description default"
* configuration2
  - lang = "it"
  - title = "Title it"
  - description = "Description it"
* configuration3
  - lang = "de"
  - title = "Title de"
  - description = "Description de"

| Lang set | Configuration used |
| --- | --- |
| without setting | configuration1 |
| .withLang("it") | configuration2 |
| .withLang("es") | configuration1 ( no lang, fallback configuration "default" used ) |
