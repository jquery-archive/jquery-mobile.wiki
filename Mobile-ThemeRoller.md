Initial ideas for the mobile ThemeRoller requirements. Consider making this a simple JS tool that can read and edit the theme CSS and be extensible by developers so it can slot into their tools.

Simple mockup.
<img src="http://jquerymobile.com/wp-content/uploads/2011/06/ThemeRoller-13june2011_tr-mobile1.png"/>

## GLOBAL SETTINGS /////////////////////////

Active state = Same as one of swatches below

Box Corner radius [0.6em]
Button corner radius [1em]

Icon [black|white]
Disc color [hex]
Disc opacity [%]



## SWATCHES /////////////////////////

- Default to 5 swatches (A, B, C, D, E), can add up to 26 total (A-Z) 
- Each swatch has the following fields for these 5 elements:
   Bar / Body / Button up / Button hover /Button down

* font-family [input]
* font-weight [normal|bold]
* text-color [hex]
* text-shadow [blur][offset][offset][hex]

* border [hex]
* background-color [hex]
* background-image [hex][hex] = 2 stop gradient, can specify img

* Icon [black|white]

