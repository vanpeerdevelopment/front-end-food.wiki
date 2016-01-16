## [Meta Tags](https://developer.mozilla.org/nl/docs/Web/HTML/Element/meta)
Using the HTML `<meta>` element it is possible to put metadata in HTML files. It can be used to set all kinds of metadata.

``` html
<html>
<head>
    <meta charset="utf-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
	...
</head>
<body>
	...
</body>
</html>
```

* `charset`  
The first example sets the character set that needs to be used to process this page. In this example `utf-8`.
* `http-equiv="X-UA-Compatible"`  
`http-equiv` meta tags are used to pass information that is normally given by the web server. In this case the [compatibility mode for Internet Explorer](http://stackoverflow.com/questions/6771258/whats-the-difference-if-meta-http-equiv-x-ua-compatible-content-ie-edge-e) is set to edge.
* `name="viewport"`  
`name` meta tags are used to set document level metadata. In this case the [viewport](https://developer.mozilla.org/en-US/docs/Mozilla/Mobile/Viewport_meta_tag) meta tag is set which gives information about the initial size of the viewport in which the web page is shown. This is a important meta tag to add on a mobile-optimized page.

## [Material Design](https://www.google.com/design/spec/material-design)
Limit your selection of colors by choosing three hues from the primary palette and one accent color from the secondary palette. 

Toolbars and larger color blocks should use the 500 color of the primary color of your app. The status bar should be the darker 700 tint of your primary color.

Use the accent color for your primary action button and components like switches or sliders.

[Material Icons](https://design.google.com/icons/)

### [Install](https://material.angularjs.org/latest/getting-started)
``` bash
bower install -S angular
bower install -S angular-animate # used by material for animations, module loaded in ngMaterial
bower install -S angular-aria # used by material for accessibility features
bower install -S angular-material
```

1. load js
<script type="text/javascript" src="vendor/angular.min.js"></script>
<script type="text/javascript" src="vendor/angular-animate.min.js"></script>
<script type="text/javascript" src="vendor/angular-aria.min.js"></script>
<script type="text/javascript" src="vendor/angular-material.min.js"></script>

2. load css


3. add ngMaterial as angular dependency in CoreModule
export default angular.module("app.core", ["ngMaterial", ...]);

4. <meta http-equiv="X-UA-Compatible" content="IE=edge"> -> to enable highest ie mode
    <meta name="viewport" content="width=device-width, initial-scale=1"> -> to make it work on mobile



## To Do
* favicon
* [Bootstrap](http://getbootstrap.com/)
* [Bootstrap angular](https://angular-ui.github.io/bootstrap/)
* [Material Design](https://www.google.com/design/spec/material-design/introduction.html)
* [Angular Material Design](https://material.angularjs.org/)
* [Foundation](http://foundation.zurb.com/)
* [Semantic UI](http://semantic-ui.com/)
* [Bootstrap Material Design](https://fezvrasta.github.io/bootstrap-material-design/)
* [D3](http://d3js.org/)
* gulp: [htmlmin](https://github.com/jonschlinkert/gulp-htmlmin), [htmlhint](https://github.com/bezoerb/gulp-htmlhint), images
