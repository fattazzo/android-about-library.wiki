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

**Schema (version draft-07)**

<details><summary>Show/Hide</summary>
<p>

```yaml
{
  "$id": "http://example.com/example.json",
  "type": "object",
  "properties": {
    "author": {
      "$id": "/properties/author",
      "type": "object",
      "properties": {
        "name": {
          "$id": "/properties/author/properties/name",
          "type": "string",
          "title": "The Name",
          "default": "",
          "examples": [
            "Gianluca Fattarsi"
          ]
        },
        "email": {
          "$id": "/properties/author/properties/email",
          "oneOf": [
            {
              "type": "null"
            },
            {
              "type": "string"
            }
          ],
          "title": "The Email Schema ",
          "default": null,
          "examples": [
            "fattazzo82@gmail.com"
          ]
        },
        "github": {
          "$id": "/properties/author/properties/github",
          "oneOf": [
            {
              "type": "null"
            },
            {
              "type": "string"
            }
          ],
          "title": "The Github Schema ",
          "default": null,
          "examples": [
            "https://github.com/fattazzo"
          ]
        },
        "facebook": {
          "$id": "/properties/author/properties/facebook",
          "oneOf": [
            {
              "type": "null"
            },
            {
              "type": "string"
            }
          ],
          "title": "The Facebook Schema ",
          "default": null,
          "examples": [
            "https://www.facebook.com/Fattazzo"
          ]
        },
        "twitter": {
          "$id": "/properties/author/properties/twitter",
          "oneOf": [
            {
              "type": "null"
            },
            {
              "type": "string"
            }
          ],
          "title": "The Twitter Schema ",
          "default": null,
          "examples": [
            null
          ]
        },
        "googleplus": {
          "$id": "/properties/author/properties/googleplus",
          "oneOf": [
            {
              "type": "null"
            },
            {
              "type": "string"
            }
          ],
          "title": "The Googleplus Schema ",
          "default": null,
          "examples": [
            "https://plus.google.com/+GianlucaFattarsi"
          ]
        },
        "linkedin": {
          "$id": "/properties/author/properties/linkedin",
          "oneOf": [
            {
              "type": "null"
            },
            {
              "type": "string"
            }
          ],
          "title": "The Linkedin Schema ",
          "default": null,
          "examples": [
            "https://www.linkedin.com/in/gianluca-fattarsi"
          ]
        },
        "website": {
          "$id": "/properties/author/properties/website",
          "oneOf": [
            {
              "type": "null"
            },
            {
              "type": "string"
            }
          ],
          "title": "The Website Schema ",
          "default": null,
          "examples": [
            null
          ]
        }
      },
      "required": [
        "name"
      ]
    },
    "projects": {
      "$id": "/properties/projects",
      "type": "array",
      "items": {
        "$id": "/properties/projects/items",
        "type": "object",
        "properties": {
          "id": {
            "$id": "/properties/projects/items/properties/id",
            "type": "string",
            "title": "The project unique Id",
            "default": "",
            "examples": [
              "com.gmail.fattazzo.meteo"
            ]
          },
          "group": {
            "$id": "/properties/projects/items/properties/group",
            "enum": [
              "app",
              "web",
              "library",
              "other"
            ],
            "title": "The Group",
            
            "examples": [
              "ext3"
            ]
          },
          "icon": {
            "$id": "/properties/projects/items/properties/icon",
            "type": "string",
            "title": "The Icon",
            "default": "",
            "examples": [
              "https://lh5.ggpht.com/a9f5u65dd-GgFGbLaDO5XauCNcjtJqOkSDqR_xDJ9vbT4MqutzLz0dfsWBtGBH2Ij6sq=h150"
            ]
          },
          "playStoreUrl": {
            "$id": "/properties/projects/items/properties/playStoreUrl",
            "oneOf": [
              {
                "type": "null"
              },
              {
                "type": "string"
              }
            ],
            "title": "The Google Play Store url",
            "default": null,
            "examples": [
              "https://play.google.com/store/apps/details?id=com.gmail.fattazzo.meteo"
            ]
          },
          "githubUrl": {
            "$id": "/properties/projects/items/properties/githubUrl",
            "oneOf": [
              {
                "type": "null"
              },
              {
                "type": "string"
              }
            ],
            "title": "The Github url",
            "default": null,
            "examples": [
              "https://github.com/fattazzo/meteo"
            ]
          },
          "wikiUrl": {
            "$id": "/properties/projects/items/properties/wikiUrl",
            "oneOf": [
              {
                "type": "null"
              },
              {
                "type": "string"
              }
            ],
            "title": "The Wikiurl url",
            "default": null,
            "examples": [
              "https://github.com/fattazzo/meteo/wiki"
            ]
          },
          "appleStoreUrl": {
            "$id": "/properties/projects/items/properties/appleStoreUrl",
            "oneOf": [
              {
                "type": "null"
              },
              {
                "type": "string"
              }
            ],
            "title": "The Apple Store url",
            "default": null,
            "examples": [
              null
            ]
          },
          "websiteUrl": {
            "$id": "/properties/projects/items/properties/websiteUrl",
            "oneOf": [
              {
                "type": "null"
              },
              {
                "type": "string"
              }
            ],
            "title": "The Website url",
            "default": null,
            "examples": [
              null
            ]
          },
          "image": {
            "$id": "/properties/projects/items/properties/image",
            "oneOf": [
              {
                "type": "null"
              },
              {
                "type": "string"
              }
            ],
            "title": "The main image",
            "default": null,
            "examples": [
              "https://lh5.ggpht.com/xpKYeB9Nmbv2ZLDLPJT52hIpVoAAbPLAm-_jCPSTuFutNynZ6WYujmkWXcFiQjcQTRk=h250"
            ]
          },
          "i18n": {
            "$id": "/properties/projects/items/properties/i18n",
            "type": "array",
            "items": {
              "$id": "/properties/projects/items/properties/i18n/items",
              "type": "object",
              "properties": {
                "lang": {
                  "$id": "/properties/projects/items/properties/i18n/items/properties/lang",
                  "type": "string",
                  "title": "The Language",
                  "default": "default",
                  "examples": [
                    "default"
                  ]
                },
                "title": {
                  "$id": "/properties/projects/items/properties/i18n/items/properties/title",
                  "type": "string",
                  "title": "The Title",
                  "default": "",
                  "examples": [
                    "Weather of Trentino"
                  ]
                },
                "description": {
                  "$id": "/properties/projects/items/properties/i18n/items/properties/description",
                  "type": "string",
                  "title": "The Description",
                  "default": "",
                  "examples": [
                    "Weather information obtained through Forecasts and Planning Office of the Autonomous Province of Trento from site: http://dati.trentino.it provided by www.meteotrentino.it"
                  ]
                }
              },
              "required": [
                "lang",
                "title",
                "description"
              ]
            }
          }
        },
        "required": [
          "id",
          "group",
          "icon",
          "i18n"
        ]
      }
    }
  }
}
```

</p>
</details>

<br><br>

**Example file** 

<details><summary>Show/Hide</summary>
<p>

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
      "group": "app",
      "icon": "https://lh5.ggpht.com/a9f5u65dd-GgFGbLaDO5XauCNcjtJqOkSDqR_xDJ9vbT4MqutzLz0dfsWBtGBH2Ij6sq=h150",
      "playStoreUrl": "https://play.google.com/store/apps/details?id=com.gmail.fattazzo.meteo",
      "githubUrl": "https://github.com/fattazzo/meteo",
      "wikiUrl": "https://github.com/fattazzo/meteo/wiki",
      "appleStoreUrl": null,
      "websiteUrl": null,
      "image": "https://lh5.ggpht.com/xpKYeB9Nmbv2ZLDLPJT52hIpVoAAbPLAm-_jCPSTuFutNynZ6WYujmkWXcFiQjcQTRk=h250",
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
      "group": "app",
      "icon": "https://raw.githubusercontent.com/wiki/fattazzo/total-gp-world/images/logo.png",
      "playStoreUrl": "https://play.google.com/store/apps/details?id=com.gmail.fattazzo.formula1world",
      "githubUrl": "https://github.com/fattazzo/total-gp-world",
      "wikiUrl": "https://github.com/fattazzo/total-gp-world/wiki",
      "appleStoreUrl": null,
      "websiteUrl": null,
      "image": "https://lh3.googleusercontent.com/-x9tE1XBxqvwgKc6G6Syq1jU_gzkdMYaFWFyyuW4xT-lhOJdoaBBaZyOzeshn-WD9mQ=h250",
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
      "group": "library",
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

</p>
</details>

<br><br>

Data and schema can be validated online at [JSON Schema Validator](https://www.jsonschemavalidator.net/).