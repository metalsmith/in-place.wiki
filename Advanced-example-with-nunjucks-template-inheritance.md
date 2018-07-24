Instead of using metalsmith-layouts for template inheritance, it's also possible to use a language that supports inheritance directly with metalsmith-in-place.

## Install metalsmith and metalsmith-in-place:

```bash
$ npm install metalsmith metalsmith-in-place
```

## Install appropriate jstransformers
  
We're using nunjucks, since it natively supports template inheritance, so we'll also need to install `jstransformer-nunjucks`:

```bash
$ npm install jstransformer-nunjucks
```

## Configure metalsmith

We'll create a metalsmith.json configuration file and a file for metalsmith-in-place to process:

`./metalsmith.json`

```json
{
  "source": "src",
  "destination": "build",
  "plugins": {
    "metalsmith-in-place": true
  }
}
```

`./src/index.njk`

```nunjucks
{% extends "base.html" %}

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

The biggest thing I learned when using only in-place was to use the extends tag in the source file to apply a template file and then to use a file path that points to the working directory. Once I understood that I was “over the hurdle”. I think we should add that back.

Files located in the src folder are transformed by Metalsmith into an object and thus are read from memory and not from disk. It means that Nunjucks cannot resolve relative paths inside of this folder. That's why the _extends_ tag in _src/index.njk_ must have a path that allows Nunjucks to find the file: `./layouts/layout.njk`. In this case `./` is the directory in which build.js is located in.

Files located outside the src folder are not transformed by Metalsmith and thus are read from disk. In this case, Nunjucks can resolve relative paths. That's why the include tag in _layouts/layout.njk_ has a relative path `partials/footer.njk`.