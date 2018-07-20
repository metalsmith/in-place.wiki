Note: _This article is specific to metalsmith-in-place 4.1.1 and Metalsmith-layouts 2.1.0_

When using Markdown in our source files and Nunjucks for templating, using Metalsmith-in-place and Metalsmith-layouts together is a simple way to avoid conflicts between Markdown and Nunjucks, by separating the nunjucks syntax from the markdown syntax.

Before we can use the plugins we’ll need to install jstransformer-nunjucks and jstransformer-markdown. All files that we want to render with Nunjucks must have a .njk extension.

Consider the following example:

### Example File System

- src
  - index.md.njk
- layouts
  - body.njk
  - layout.njk
  - partials
    - footer.njk
    - header.njk
- build.js


### src/index.md.njk
````
---
title: Hello Title ;-)
layout: body.njk

footnote: this is a footnote
header_text: Vestibulum id ligula porta felis euismod semper. Nullam quis risus eget urna mollis ornare vel eu leo.
footer_text: Donec sed odio dui. Maecenas sed diam eget risus varius blandit sit amet non magna.
filter_test: I should have dashes between words
---

## This is the Content

This version uses metalsmith-layouts 2.1.0 and metalsmith-in-place 4.1.1

{{ filter_test | spaceToDash }}

_{{ footnote | toUpper }}_
````
In the frontmatter we specify body.njk as the template file. The file extensions _.md.njk_ will cause Metalsmith-in-place to first use jstransformer-nunjucks to perform all inline transformation like `{{ filter_test | spaceToDash }}` and `{{ footnote | toUpper }}`. Then jstransformer-markdown will convert markdown into HTML and finally Metalsmith-layouts will apply the page template.


### layouts/body.njk
````
{% extends "layout.njk" %}

{% block body %}
    <section class="main-content">
        {{ contents | safe }}
    </section>
{% endblock %}
````

### layouts/layout.njk

````
<!DOCTYPE html>
<html>
  <head>
    <title>{{ title }}</title>
  </head>
  <body>
    {% include "partials/header.njk" %}

    {% block body %}   
      This is the default contents
    {% endblock %}

    {% include "partials/footer.njk" %}
  </body>
</html>
````

### build.js

````
const toUpper = function (string) {
    return string.toUpperCase();
};

const spaceToDash = function (string) {
    return string.replace(/\s+/g, "-");
};

const inplace = require('metalsmith-in-place');
const metalsmith = require('metalsmith');

const templateConfig = {
    engineOptions: {
        filters: {
            toUpper: toUpper,
            spaceToDash: spaceToDash
        }
    }
};

metalsmith(__dirname)
    .source('./src/')
    .destination('./build/')
    .clean(true)
    .use(inplace(templateConfig))
    .use(layouts(templateConfig))
    .build(function (err) {
        if (err) {
            throw err;
        }
        console.log('Build finished!');
    });
````
In our build file we don't explicitly require Markdown nor Nunjucks, rather Metalsmith-in-place and Metalsmith-layouts load the respective jstransformer plugins. We access the Nunjucks environment via the engineOptions option.

For a comparison of various Metalsmith-in-place/Metalsmith-layouts and Nunjucks build processes see [this blogpost](http://www.glinka.co/blog/metalsmith-layouts-nunjucks/)