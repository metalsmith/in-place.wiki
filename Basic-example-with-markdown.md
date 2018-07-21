You can use `metalsmith-in-place` with metalsmith's [Javascript API](https://github.com/segmentio/metalsmith#api) or the [CLI](https://github.com/segmentio/metalsmith#cli). For this example we'll use the cli:

## Install metalsmith and metalsmith-in-place:

```bash
$ npm install metalsmith metalsmith-in-place
```

## Install appropriate jstransformers
  
In this case we'll use markdown, so we'll also need to install `jstransformer-markdown`:

```bash
$ npm install jstransformer-markdown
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

`./src/index.md`

```markdown
## A title
A paragraph of text here, with a [link](http://www.page.com).
```

## Build

To build just run the metalsmith CLI (note that you'll need npm@5.2.0 or higher to use npx):

```bash
$ npx metalsmith
```

Which will output the following file:

`./build/index.html`

```html
<h2>A title</h2>
<p>A paragraph of text here, with a <a href="http://www.page.com">link</a>.</p>
```
