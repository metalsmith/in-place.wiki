# When to use metalsmith-in-place and/or metalsmith-layouts

When to use Metalsmith-in-place and/or Metalsmith-layouts is a question that is often asked but there is no generic answer - the answer depends on the use-case.

Metalsmith-in-place can be used for anything. In some cases, using metalsmith-layouts may be a simple way to resolve conflicts between markdown and a specific templating language, by separating templating syntax from the markdown syntax, but it is not it's only use-case. The original goal of layouts was to allow for languages like handlebars to be used more easily with metalsmith templating because it allows for a simple way to specify what template to render the content into. In-place does not add anything like that and just renders all extensions with the appropriate engine.

## How do the plugins work
Under the hood these plugin use [jstransformers](https://github.com/jstransformers) to render layouts. Since there are over a 100 jstransformers we don't install them automatically, so you'll need to install the jstransformer for the language you want to use.

For example, to render Nunjucks you would install [jstransformer-nunjucks](https://github.com/jstransformers/jstransformer-nunjucks), to render Handlebars you would install [jstransformer-handlebars](https://github.com/jstransformers/jstransformer-handlebars), etc. The plugin will then automatically detect which jstransformers you've installed. See the [jstransformer organisation](https://github.com/jstransformers) for all available jstransformers and [this dictionary](https://github.com/jstransformers/inputformat-to-jstransformer/blob/master/dictionary.json) to see which extensions map to which jstransformer.



# Use Cases

[Using Metalsmith-in-place and Metalsmith-layouts with Nunjucks](https://github.com/metalsmith/metalsmith-in-place/wiki/Using-Metalsmith-in-place-and-Metalsmith-layouts-with-Nunjucks)

[Using Metalsmith-in-place with Nunjucks](https://github.com/metalsmith/metalsmith-in-place/wiki/Using-Metalsmith-in-place-with-Nunjucks)
