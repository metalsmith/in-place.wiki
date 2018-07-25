You can use `metalsmith-in-place` with metalsmith's [javascript API](https://github.com/segmentio/metalsmith#api) or the [CLI](https://github.com/segmentio/metalsmith#cli). For this example we'll use the javascript API:

## Install metalsmith and metalsmith-in-place:

```bash
$ npm install metalsmith metalsmith-in-place
```

## Install remaining dependencies
  
Since we're using markdown we'll need to install a markdown jstransformer. For this example we'll use [marked](https://marked.js.org), so we'll also need to install `jstransformer-marked`. And finally, for the highlighting we're using [highlight.js](https://highlightjs.org/):

```bash
$ npm install jstransformer-marked highlight.js
```

## Configure metalsmith

We'll create a build script and a markdown file for metalsmith-in-place to process:

`./build.js`

```javascript
const metalsmith = require('metalsmith');
const inPlace = require('metalsmith-in-place');

metalsmith(__dirname)
  .source('src')
  .destination('build')
  .use(inPlace({
    engineOptions: {
      highlight: code => require('highlight.js').highlightAuto(code).value
    }
  }))
  .build(error => {
    if (error) throw error;
  });
```

As you can see, we're setting the `engineOptions` option for metalsmith-in-place. `engineOptions` will be passed on to the jstransformers we're using, which in this case is `jstransformer-marked`. We're using the [code highlighting example from the marked documentation](https://marked.js.org/#/USING_ADVANCED.md).

`./src/index.md`

````markdown
Below is a code block, indicated by the three backticks:

```javascript
const variable = "value"
console.log(variable);
```
````

The file above contains the code that we want to highlight.

## Build

To build just run the `build.js` build script:

```bash
$ node build.js
```

Which will output the following file:

`./build/index.html`

```html
<p>Below is a code block, indicated by the three backticks:</p>
<pre><code class="lang-javascript">const <span class="hljs-keyword">variable</span> = <span class="hljs-string">"value"</span>
console.log(<span class="hljs-keyword">variable</span>);
</code></pre>
```
