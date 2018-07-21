# The difference between metalsmith-layouts and metalsmith-in-place

Simply put, layouts is a easy way to wrap your source files in a template. The other plugin, metalsmith-in-place, just renders the content in your source files.

A common way of using them would be to use metalsmith-in-place to render your markdown source files to html, and then to use metalsmith-layouts to wrap the result in a common base template.

# Use Cases

[Basic example with markdown](https://github.com/metalsmith/metalsmith-in-place/wiki/Basic-example-with-markdown)

A lot of people prefer to write their content in markdown instead of directly in html. This example shows you how to use metalsmith-in-place to transform markdown to html.

[Using Metalsmith-in-place and Metalsmith-layouts with Nunjucks](https://github.com/metalsmith/metalsmith-in-place/wiki/Using-Metalsmith-in-place-and-Metalsmith-layouts-with-Nunjucks)

[Using Metalsmith-in-place with Nunjucks](https://github.com/metalsmith/metalsmith-in-place/wiki/Using-Metalsmith-in-place-with-Nunjucks)
