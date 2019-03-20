# Light the Bridge
This triggers when the high level bridge changes color. If you want to get nitty gritty, we use [this](https://twitrss.me/twitter_search_to_rss/?term=LighttheBridge%20from:CityofEdmonton) RSS feed to monitor when tweets are sent out. For a more visual representation, see [here](https://twitter.com/search?src=typd&q=%23lightthebridge%20from%3ACityofEdmonton&lang=en).

We currently send the following [ingredients](https://platform.ifttt.com/docs/glossary#ingredient):

| Ingredient  | Description |
| ------------- | ------------- |
| EventTitle  | The title of the event  |
| EventDescription  | The content of the Tweet  |
| ColorDescription  | Human readable description of the colors  |
| CreatedAt  | When the Tweet was first noticed  |
| Color1  | The first bridge color |
| Color2  | The second bridge color  |
| Color3  | The third bridge color  |
| Color4  | The fourth bridge color  |

Note that due to a current bug, all of the color fields are currently blank. Track [this](https://github.com/CityofEdmonton/IFTTT-Edmonton/issues/69) issue for progress.