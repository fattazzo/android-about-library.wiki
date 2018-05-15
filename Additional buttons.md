In addition of the buttons created with the standard properties of the data source, custom buttons can be added for any sections:

**About this app**: ```.withAdditionalAppButton(buttons)```

**Author**: ```.withAdditionalAuthorButtons(buttons)```

**Other projects**: ```.withAdditionalProjectButtons(appId, buttons)```

"About this app" and "Other projects" sections require ```AboutButton```, "Author" section require ```AboutFab```

### ```AboutButton``` available method configuration

| Method | Param | Description |
| --- | --- | --- |
| withText | ```Int``` | Set text with resource |
| withText | ```String``` | Set text from string |
| withTextColor | ```Int``` | Set text color with resource  |
| withBackgroundDark | ```Boolean``` | Enable dark background color |
| withDrawable | ```android.graphics.drawable.Drawable``` | Set left drawable |
| withDrawable | ```Int``` | Set left drawable with resource |
| withAction |  ```View.OnClickListener``` | Action executed when the view is clicked |
| withUrl | ```String``` | URL to open when the view is clicked |
| create | | Create the view |

### ```AboutFab``` available method configuration

| Method | Param | Description |
| --- | --- | --- |
| withColor | ```Int``` | Set the FloatingActionButton color |
| withDrawable | ```android.graphics.drawable.Drawable``` | Set left drawable |
| withDrawable | ```Int``` | Set left drawable with resource |
| withAction |  ```View.OnClickListener``` | Action executed when the view is clicked |
| withUrl | ```String``` | URL to open when the view is clicked |
| create | | Create the view |
