To help you to get started with metalsmith templating, we've created a collection of examples that demonstrate common use-cases. The examples are written for the latest major versions of metalsmith-in-place and metalsmith-layouts.

Feel free to contribute new examples or update existing ones. To help newcomers, please keep the examples as simple and clear as possible, and try to stick to the existing style. If anything is unclear, feel free to let us know in our [slack channel](http://metalsmith-slack.herokuapp.com/) so we can improve it!

# Examples

[Basic example with markdown](https://github.com/metalsmith/metalsmith-in-place/wiki/Basic-example-with-markdown)

A lot of people prefer to write their content in markdown instead of directly in html. This example shows you how to use metalsmith-in-place to transform markdown to html.

[Basic example with nunjucks](https://github.com/metalsmith/metalsmith-in-place/wiki/Basic-example-with-nunjucks)

Another common use-case is using a templating engine to render variables in your html. This example shows you how you'd use nunjucks to achieve this.

[Advanced example with markdown and nunjucks](https://github.com/metalsmith/metalsmith-in-place/wiki/Advanced-example-with-markdown-and-nunjucks)

Using markdown posts with a nunjucks template

A common way of building a blog with metalsmith would be to use metalsmith-in-place to render your markdown source files to html, and then to use metalsmith-layouts to wrap the result in a common base template. (explain difference a bit:  It is common to use both metalsmith-layouts and metalsmith-in-place to generate a static site with metalsmith. Simply put, metalsmith-layouts is a easy way to wrap your source files in a template. The other plugin, metalsmith-in-place, just renders the content in your source files.)