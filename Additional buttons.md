In addition of the buttons created with the standard properties of the data source, custom buttons can be added for these sections:

**About this app**: ```.withAdditionalAppButton(buttons)```


**Other projects**: ```.withAdditionalProjectButtons(appId, buttons)```

All buttons must be of type ```AboutButton```

### ```AboutButton``` available method configuration

| Method | Param | Description |
| --- | --- | --- |
| withText | ```Int``` | Set text with resource |
| withText | ```String``` | Set text from string |
| withTextColor | ```Int``` | Set text color with resource  |
| withBackgroundDark | ```Boolean``` | Enable dark background color |
| withDrawable | ```android.graphics.drawable.Drawable``` | Set left drawable |
| withDrawable | ```Int``` | Set left drawable with resource |
| create |   | Create the view |

The library provides 2 implementations of the AboutButton class

### ```AboutActionButton```

Constructor parameters:

| Param | Description |
| --- | --- |
| ```android.content.Context``` | Context |
| ```View.OnClickListener``` | Action executed when the view is clicked |

### ```AboutUrlButton```

Constructor parameters:

| Param | Description |
| --- | --- |
| ```android.content.Context``` | Context |
| ```String``` | URL to open when the view is clicked |
