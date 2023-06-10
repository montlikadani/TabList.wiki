_TabList_ uses a basic hexadecimal formatting to access custom color. Obviously RGB is also supported, to use hex use the `#` hash character to define.

Example codes:
- ![#AABDCF](http://placehold.jp/AABDCF/AABDCF/15x15.png?text=%2B) `#AABDCF`
- ![#154232](http://placehold.jp/154232/154232/15x15.png?text=%2B) `#154232`

https://www.checkyourmath.com/convert/color/hexadecimal_decimal.php

## Gradient
Gradient formatting can be used starting from **TabList v5.6.9+**, you need `{gradient=#RRRRGB:#RRRRGB}Text to format{/gradient}` variable to format a specific text. The closing tag `{/gradient}` should exists at the end of your text to correctly format, if it is not exists, the coloring will be ignored. You can only use hexadecimal colors for coloring. Simple blue, white, red, etc. color is not available. Currently, you can only enter 2 hex colors, the first one will be the start and the second will be the end.

## Minimessage
From version **v5.7.1+** of TabList you will be able to use [Minimessage](https://docs.advntr.dev/minimessage/index.html) format in tablist or in groups too. Follow the documentation for more