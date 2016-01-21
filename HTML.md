## [Meta Tags](https://developer.mozilla.org/nl/docs/Web/HTML/Element/meta)
Using the HTML `<meta>` element it is possible to put metadata in HTML files. It can be used to set all kinds of metadata.

``` html
<html>
<head>
    <meta charset="utf-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
	<link rel="shortcut icon" type="image/png" href="favicon">

	<!-- android -->
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="theme-color" content="#795548">
    <link rel="icon" type="image/png" sizes="192x192" href="icon-192x192.png">
    <!-- apple -->
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black">
    <link rel="apple-touch-icon" type="image/png" href="icon-192x192.png">
    <link rel="apple-touch-startup-image" type="image/png" href="icon-192x192.png">
    <!-- windows -->
    <meta name="msapplication-navbutton-color" content="#795548">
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
* `rel="shortcut icon"`  
This meta tag is used to set the `favicon` for the application. This will be used to show in the tab of the browser window.
* ...  
The next set of tags is used to set the color of the browser toolbar and status bar on mobile devices and to make it possible to save the site to the home screen and open it as a separate app without browser toolbar. More information on this can be found [here](https://bearhagen.com/blog/category/coding/html/) and [here](https://developers.google.com/web/fundamentals/design-and-ui/browser-customization/great-icons?hl=en).

## [Material Design](https://www.google.com/design/spec/material-design)
### [Icons](https://www.google.com/design/spec/style/icons.html)
Icons are a very important way of branding your product an application. To make nice and uniform icons material design created an entire specification how to create material icons. This [YouTube clip](https://www.youtube.com/watch?v=ZoRE9bv1mcc) gives a step-by-step explanation how to create material icons in Adobe Illustrator. A nice set of icons, based on the material design icon specification, can be found [here](https://design.google.com/icons/) and can be used to enhance an application.

### Todo
Limit your selection of [colors](https://www.google.com/design/spec/style/color.html) by [choosing](https://www.materialpalette.com) three hues from the primary palette and one accent color from the secondary palette. -> configure on [$mdThemingProvider](https://material.angularjs.org/latest/Theming/03_configuring_a_theme)

Toolbars and larger color blocks should use the 500 color of the primary color of your app. The status bar should be the darker 700 tint of your primary color.

Use the accent color for your primary action button and components like switches or sliders.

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

## Other Interesting Links
* [Bootstrap](http://getbootstrap.com/)
* [Bootstrap angular](https://angular-ui.github.io/bootstrap/)
* [Bootstrap Material Design](https://fezvrasta.github.io/bootstrap-material-design/)
* [Foundation](http://foundation.zurb.com/)
* [Semantic UI](http://semantic-ui.com/)
* [D3](http://d3js.org/)
* [Web Fundamentals](https://developers.google.com/web/fundamentals/?hl=en)
* gulp: [htmlmin](https://github.com/jonschlinkert/gulp-htmlmin), [htmlhint](https://github.com/bezoerb/gulp-htmlhint), images
