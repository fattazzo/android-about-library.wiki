![](./images/entity_diagram.png)

The AboutView can load all data in three ways:

### 1. From Url

```java
AboutViewBuilder().withInfoUrl(INFO_URL)
```



### 2. From ```JSON``` string

```java
val jsonString = "{
                    \"author\": {
                    \"name\": \"Gianluca Fattarsi\",
                    ...
                    },
                    \"projects\": [
                      { project1 },
                      { project2}
                    ]
                  }"
AboutViewBuilder().withInfoJsonSring(jsonString)
```

### 3. From ```Info``` object instance

```java
AboutViewBuilder().withInfo(Info())
```

## JSON format

**Specification**
```yaml
{
  "author": { #required
    "name": {"type": "string"}, #required
    "email": {"type": "string"}, #required
    "github": {"type": "string"},
    "facebook": {"type": "string"},
    "twitter": {"type": "string"},
    "googleplus": {"type": "string"},
    "linkedin": {"type": "string"},
    "website": {"type": "string"}
  },
  "projects": { #array required
    "items": {
      "id": {"type": "string"}, #required
      "icon": {"type": "string"}, #required
      "image": {"type": "string"},
      "playStoreUrl": {"type": "string"},
      "githubUrl": {"type": "string"},
      "wikiUrl": {"type": "string"},
      "appleStoreUrl": {"type": "string"},
      "websiteUrl": {"type": "string"},
      "i18n": { # array #required
        "items":
          "lang": {"type": "string"}, #required
          "title": {"type": "string"}, #required
          "description": {"type": "string"} #required
      }
  }
}
```

**Example**
```javascript
{
  "author": {
    "name": "Gianluca Fattarsi",
    "email": "fattazzo82@gmail.com",
    "github": "https://github.com/fattazzo",
    "facebook": "https://www.facebook.com/Fattazzo",
    "twitter": null,
    "googleplus": "https://plus.google.com/+GianlucaFattarsi",
    "linkedin": "https://www.linkedin.com/in/gianluca-fattarsi",
    "website": null
  },
  "projects": [
    {
      "id": "com.gmail.fattazzo.meteo",
      "icon": "https://lh5.ggpht.com/a9f5u65dd-GgFGbLaDO5XauCNcjtJqOkSDqR_xDJ9vbT4MqutzLz0dfsWBtGBH2Ij6sq=h150",
      "image" : "https://lh5.ggpht.com/xpKYeB9Nmbv2ZLDLPJT52hIpVoAAbPLAm-_jCPSTuFutNynZ6WYujmkWXcFiQjcQTRk=h250",
      "playStoreUrl": "https://play.google.com/store/apps/details?id=com.gmail.fattazzo.meteo",
      "githubUrl": "https://github.com/fattazzo/meteo",
      "wikiUrl": "https://github.com/fattazzo/meteo/wiki",
      "appleStoreUrl": null,
      "websiteUrl": null,
      "i18n": [
        {
          "lang": "default",
          "title": "Weather of Trentino",
          "description": "Weather information obtained through Forecasts and Planning Office of the Autonomous Province of Trento from site: http://dati.trentino.it provided by www.meteotrentino.it"
        },
        {
          "lang": "it",
          "title": "Meteo del Trentino",
          "description": "Informazioni meteo ottenute tramite l'Ufficio Previsioni e Pianificazione della Provincia Autonoma di Trento dal sito: http://dati.trentino.it forniti da www.meteotrentino.it"
        }
      ]
    },
    {
      "id": "com.gmail.fattazzo.formula1world",
      "icon": "https://raw.githubusercontent.com/wiki/fattazzo/total-gp-world/images/logo.png",
      "image" : "https://lh3.googleusercontent.com/-x9tE1XBxqvwgKc6G6Syq1jU_gzkdMYaFWFyyuW4xT-lhOJdoaBBaZyOzeshn-WD9mQ=h250",
      "playStoreUrl": "https://play.google.com/store/apps/details?id=com.gmail.fattazzo.formula1world",
      "githubUrl": "https://github.com/fattazzo/total-gp-world",
      "wikiUrl": "https://github.com/fattazzo/total-gp-world/wiki",
      "appleStoreUrl": null,
      "websiteUrl": null,
      "i18n": [
        {
          "lang": "default",
          "title": "Total GP world",
          "description": "With Total GP world you will have all the informations about formula 1 you need: results, rankings, updated timetables and comparisons from the season 1950 to the present.\nThe app is still in the beginning, so updates will follow, and will add more and more content from time to time."
        },
        {
          "lang": "it",
          "title": "Total GP world",
          "description": "Con Total GP world potrai avere tutte le informazioni sul mondo della formula 1 che ti servono: risultati, classifiche, calendario aggiornato e comparazioni dalla stagione 1950 fino ad oggi."
        }
      ]
    },
    {
      "id": "com.gmail.fattazzo.aboutlibrary",
      "icon": "https://raw.githubusercontent.com/wiki/fattazzo/android-about-library/images/info.png",
      "playStoreUrl": null,
      "githubUrl": "https://github.com/fattazzo/android-about-library",
      "wikiUrl": "https://github.com/fattazzo/android-about-library/wiki",
      "appleStoreUrl": null,
      "websiteUrl": "https://fattazzo.github.io/android-about-library/",
      "i18n": [
        {
          "lang": "default",
          "title": "Android About Library",
          "description": "The AboutLibraries library allows you to easily generate beautiful about view fully customizable with less effort and code"
        },
        {
          "lang": "it",
          "title": "Android About Library",
          "description": "La libreria AboutLibraries permette di generare in modo semplice un pagina di about interamente customizzabile con poco sforzo e codice"
        }
      ]
    }
  ]
}
```
