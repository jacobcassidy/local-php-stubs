# Local PHP Stubs logo

- Revision: 1, approved by Jacob Cassidy on December 30, 2026
- Scope: The symbol, the wordmark, and the two together, in black or white. There is no color version, app icon or favicon
- Editable source: [`local-php-stubs.sketch`](../../../assets/design/logos/local-php-stubs.sketch)

![The three versions on light and dark with their clear space, the logo as a page heading and in a repository list, and six things to avoid](local-php-stubs-usage.png)

The symbol is four lines of code, cut off along one slanted edge. A stub keeps the start of each function and leaves out the rest. The name follows the same slant, so it reads as the part that was cut away.

## Which file to use

Use the SVG wherever it works, and the PNG where it doesn't. The PNG files have a transparent background.

| Version | Use it for | On light backgrounds | On dark backgrounds | Smallest height |
| --- | --- | --- | --- | --- |
| Horizontal | Page headings, and most places with room | [SVG](../../../assets/images/logos/local-php-stubs-horizontal-positive.svg), [PNG](../../../assets/images/logos/local-php-stubs-horizontal-positive@2x.png) | [SVG](../../../assets/images/logos/local-php-stubs-horizontal-reversed.svg), [PNG](../../../assets/images/logos/local-php-stubs-horizontal-reversed@2x.png) | 32 px |
| Wordmark | Where the symbol is already nearby | [SVG](../../../assets/images/logos/local-php-stubs-wordmark-positive.svg), [PNG](../../../assets/images/logos/local-php-stubs-wordmark-positive@2x.png) | [SVG](../../../assets/images/logos/local-php-stubs-wordmark-reversed.svg), [PNG](../../../assets/images/logos/local-php-stubs-wordmark-reversed@2x.png) | 20 px |
| Symbol | Small spaces, or where the name is nearby | [SVG](../../../assets/images/logos/local-php-stubs-symbol-positive.svg), [PNG](../../../assets/images/logos/local-php-stubs-symbol-positive@2x.png) | [SVG](../../../assets/images/logos/local-php-stubs-symbol-reversed.svg), [PNG](../../../assets/images/logos/local-php-stubs-symbol-reversed@2x.png) | 16 px |

Below 32 px, use the symbol instead of the horizontal version.

## Colors

| Version | Ink | Backgrounds |
| --- | --- | --- |
| Positive | `#111111`, RGB 17 17 17 | White and light gray, such as `#F6F8FA` |
| Reversed | `#F5F5F5`, RGB 245 245 245 | Black and dark gray, such as `#0D1117` |

## Size and space

- **Sharpest sizes:** use a height that is a multiple of 16 px, such as 48 or 64. The gaps stay open at other sizes, but their edges look a little soft.
- **Clear space:** keep a quarter of the logo's height empty on every side. At 48 px, that's 12 px.

## Avoid

- Stretching, squeezing, cropping or rotating the logo.
- Changing its colors, or adding outlines, shadows or gradients.
- Putting the black version on a dark background, or the white one on a light background.
- Straightening the cut, filling the gaps, or making the four lines equally thick.
- Rebuilding the wordmark in another font, putting it on one line, or lining up its left edges. Ordinary headings and text can use any font.
- Making "PHP" larger, bolder or a different color than the other words.
- Combining the logo with the PHP, WordPress or Intelephense logos, or using it in a way that suggests that any of them made or endorses this project.

## Accessible name

The accessible name is "Local PHP Stubs". When the name is already in the text beside the logo, hide the logo from screen readers, for example with an empty `alt`.

On a page with light and dark themes, such as a GitHub README:

```html
<picture>
  <source
    media="(prefers-color-scheme: dark)"
    srcset="assets/images/logos/local-php-stubs-horizontal-reversed.svg"
  />
  <img
    src="assets/images/logos/local-php-stubs-horizontal-positive.svg"
    alt="Local PHP Stubs"
    height="48"
  />
</picture>
```

## Construction and rights

- **Symbol:** original shapes in a square of 16 by 16 cells. The lines are 3, 2, 2 and 3 cells high with gaps of 2 cells, and the middle two start 4 cells in. The cut runs from 16 cells across at the top to 8 at the bottom.
- **Letters:** outlined from Barlow Bold Italic 1.408, with a little more room between the S and t, a little less between the L and o, and the round letters of Stubs ending level with the flat ones. The font is copyright 2017 [The Barlow Project Authors](https://github.com/jpt/barlow), under the [SIL Open Font License 1.1](https://openfontlicense.org/). That license allows outlining the letters and using them in a logo. No font file is included.
- **Horizontal version:** Local PHP is level with the symbol's first two lines, and Stubs with its last two. Both start the same distance from the cut: 14% of the symbol's height, at their closest point.
- **PHP's name:** in the name, it says which language the stubs are for. This is an independent project, not affiliated with or endorsed by the PHP project, WordPress or Intelephense.
- **Changes:** edit the Sketch file, export every version again and raise the revision above.
