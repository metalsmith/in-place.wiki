# The difference between metalsmith-layouts and metalsmith-in-place

Simply put, layouts is a easy way to wrap your source files in a template. The other plugin, metalsmith-in-place, just renders the content in your source files.

For example, a common way of using them would be to use metalsmith-in-place to render your markdown source files to html, and then to use metalsmith-layouts to wrap the result in a common base template.

## How do the plugins work

Under the hood these plugin use [jstransformers](https://github.com/jstransformers) to transform files. Since there are over a 100 jstransformers we don't install them automatically, so you'll need to install the jstransformer for the language you want to use.

For example, to render Nunjucks you would install [jstransformer-nunjucks](https://github.com/jstransformers/jstransformer-nunjucks), to render Handlebars you would install [jstransformer-handlebars](https://github.com/jstransformers/jstransformer-handlebars), etc. The plugin will then automatically detect which jstransformers you've installed. See the [jstransformer organisation](https://github.com/jstransformers) for all available jstransformers and [this dictionary](https://github.com/jstransformers/inputformat-to-jstransformer/blob/master/dictionary.json) to see which extensions map to which jstransformer.



# Use Cases

[Using Metalsmith-in-place and Metalsmith-layouts with Nunjucks](https://github.com/metalsmith/metalsmith-in-place/wiki/Using-Metalsmith-in-place-and-Metalsmith-layouts-with-Nunjucks)

[Using Metalsmith-in-place with Nunjucks](https://github.com/metalsmith/metalsmith-in-place/wiki/Using-Metalsmith-in-place-with-Nunjucks)
