This plugin embed four templates in:

1. [wiki.mustache](https://github.com/kongchen/swagger-maven-plugin/blob/master/src/main/resources/wiki.mustache) for wiki markup output.

2. [html.mustache](https://github.com/kongchen/swagger-maven-plugin/blob/master/src/main/resources/html.mustache) for html output, [click me](http://htmlpreview.github.io/?https://raw.github.com/kongchen/swagger-maven-plugin/master/GeneratedSamples/apidoc.html) to see a sample output.

3. [markdown.mustache](https://github.com/kongchen/swagger-maven-plugin/blob/master/src/main/resources/markdown.mustache) for markdown output, [click me](https://github.com/kongchen/swagger-maven-plugin/wiki/Sample.markdown) to see a sample output.

4. [strapdown.html.mustache](https://github.com/kongchen/swagger-maven-plugin/blob/master/src/main/resources/strapdown.html.mustache) for HTML output, [click me](http://htmlpreview.github.io/?https://raw.github.com/kongchen/swagger-maven-plugin/master/GeneratedSamples/apidoc.strapdown.html) to see a sample output.
    
    >This template actually uses [markdown.mustache](https://github.com/kongchen/swagger-maven-plugin/blob/master/src/main/resources/markdown.mustache) but generates HTML with the help of [Strapdown.js](http://strapdownjs.com/). It is **search-engine friendly**, **cross-browser** compatible and **themeable**

You can directly use them in **outputTemplate**, no extra path is needed, just the filename will be the path. e.g.:

```xml
<outputTemplate>markdown.mustache</outputTemplate>
```

If you dissatisfied with the nested templates, you can write your own ones refer to following schemas:

**Do not forget to pull your beautiful template!!**

```json

```