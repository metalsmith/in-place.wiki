Note: _This article is specific to metalsmith-in-place 4.1.1_

When using HTML in our source files and Nunjucks for templating, we can simply use the metalsmith-in-place 4.1.1+ plugin in our build process. We don't need Metalsmith-layouts in this case.

Before we can use the metalsmith-in-place 4.1.1+ plugin this way we’ll need to install jstransformer-nunjucks. All files that we want to render with Nunjucks must have a .njk extension.

Consider the following example:

### Example File System

- src
  - index.njk
- layouts
  - layout.njk
  - partials
    - footer.njk
    - header.njk
- build.js

Using Metalsmith-in-place with Nunjucks requires that we place Nunjucks syntax in the source files.

### src/index.njk
````
---
title: Hello Title

footnote: this is a footnote
header_text: Vestibulum id ligula porta felis euismod semper. Nullam quis risus eget urna mollis ornare vel eu leo.
footer_text: Donec sed odio dui. Maecenas sed diam eget risus varius blandit sit amet non magna.
filter_test: I should have dashes between words
---

{% extends "./layouts/layout.njk" %}

{% block body %}
    <section class="main-content">
        <h2>This is the Content</h2>

        <p>This version uses metalsmith-layouts 2.1.0 and metalsmith-in-place 4.1.1</p>
        <p>{{ filter_test | spaceToDash }}</p>
        <p><em>{{ footnote | toUpper }}</em></p>
    </section>
{% endblock %}
````

In _index.njk_ we inherit the base template `layout.njk` and then define the content of the block _body_. Note that we use an absolute file path in the Nunjucks extends tag. (See "Note on Paths" below)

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
Note that we use a relative file path in the Nunjucks include tag. (See "Note on Paths" below)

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
    .build(function (err) {
        if (err) {
            throw err;
        }
        console.log('Build finished!');
    });
````
In our build file we don't explicitly require Nunjucks, rather Metalsmith-in-place loads the jstransformer-nunjucks plugin. We access the Nunjucks environment via the engineOptions option.

For a comparison of various Metalsmith-in-place/Metalsmith-layouts and Nunjucks build processes see [this blogpost](http://www.glinka.co/blog/metalsmith-layouts-nunjucks/)

## Note on Paths
Files located in the src folder are transformed by Metalsmith into an object and thus are read from memory and not from disk. It means that Nunjucks cannot resolve relative paths inside of this folder. That's why the _extends_ tag in _src/index.njk_ must have a path that allows Nunjucks to find the file: `./layouts/layout.njk`. In this case `./` is the directory in which build.js is located in.

Files located outside the src folder are not transformed by Metalsmith and thus are read from disk. In this case, Nunjucks can resolve relative paths. That's why the include tag in _layouts/layout.njk_ has a relative path `partials/footer.njk`.