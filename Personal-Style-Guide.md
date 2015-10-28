### Order of CSS Classes

1. Custom class(es) in descending hierarchy
1. Ink **MANDATORY** root (See [Glossary](http://ink.sapo.pt/glossary/))
1. Ink JavaScript UI components root
1. Ink visibility constants (descending screen sizes with ```*-all``` first, where applicable)
  1. show
  1. hide
1. Ink dimension constants (descending screen sizes with ```*-all``` first, where applicable)
  1. width
1. Ink position constants
  1. horizontal
  1. vertical
1. Ink padding constants
  1. gutters
  1. horizontal spacing
  1. vertical spacing
  1. horizontal padding
  1. vertical padding
1. Ink colour constants
1. Ink font
  1. align
  1. family
  1. weight
  1. size
  1. case
1. Remaining Ink control specific constants
1. External class(es)
  1. Font Awesome
    1. root class: ```fa```
    1. glyph class: ```fa-*```
    1. modifier class(es)
      1. list
      1. size
      1. other...

**NOTES:**
* Never use ID's
* Show and hide constants should be ordered respectively; unless, for readability, pairing them to show the toggling makes more sense.