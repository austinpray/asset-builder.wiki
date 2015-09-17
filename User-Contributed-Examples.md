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

*TODO*