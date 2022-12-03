Since handlebars is quite a popular templating language, this example will show you how to render handlebars templating syntax in your source files. Make sure that the files that should be rendered as handlebars have a `.hbs` extension, since @metalsmith/in-place uses the file extension to select the appropriate jstransformer.

## Install metalsmith and @metalsmith/in-place:

```bash
$ npm install metalsmith @metalsmith/in-place
```

## Install jstransformer-handlebars
  
Since we're using handlebars, we'll also need to install `jstransformer-handlebars`:

```bash
$ npm install jstransformer-handlebars
```

## Configure metalsmith

We'll create a metalsmith.json configuration file and a file for @metalsmith/in-place to process:

`./metalsmith.json`

```json
{
  "source": "src",
  "destination": "build",
  "plugins": {
    { "@metalsmith/in-place": {} }
  }
}
```

`./src/index.hbs`

```handlebars
---
title: This is a variable, defined in the file's frontmatter
---
<h1>{{ title }}</h1>
<p>Some text here</p>
```

## Build

To build just run the metalsmith CLI (note that you'll need npm@5.2.0 or higher to use npx):

```bash
$ npx metalsmith
```

Which will output the following file:

`./build/index.html`

```html
<h1>This is a variable, defined in the file's frontmatter</h1>
<p>Some text here</p>
```