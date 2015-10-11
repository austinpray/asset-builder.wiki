All bower packages are not created equally. If you find a solution to bringing compatibility to a particular package: post it here!

## swipebox

*TODO*

## masonry

In your main bower.js file, add this into overrides:

`"masonry": {
      "main": [
        "./dist/masonry.pkgd.js"
      ]
    }`

Also, be sure that you pass a numerical value to columnWidth in the jquery call:

`$('.grid').masonry({
                  itemSelector: '.grid-item',
                  columnWidth: 35
                });`

## prism.js

In your main `bower.json` file, add this to the overrides:

`"prism" {
  "main": [
    "./prism.js",
    "./themes/prism.css"
  ]
}`

Note that `./themes/prism.css` will be whatever theme you'd like to use via the [default themes available listed here](http://prismjs.com/).

Next, in your `manifest.json` file, add this to your dependencies:

`"prism.js": {
  "bower": ["prism"]
},
"prism.css": {
  "bower": ["prism"]
}`