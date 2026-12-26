# skjsonlylightbox

[![Latest Stable Version](https://img.shields.io/packagist/v/skaras/skjsonlylightbox.svg)](https://packagist.org/packages/skaras/skjsonlylightbox)
[![TYPO3 14](https://img.shields.io/badge/TYPO3-14-orange.svg)](https://get.typo3.org/version/14)
[![TYPO3 13](https://img.shields.io/badge/TYPO3-13-orange.svg)](https://get.typo3.org/version/13)
[![TYPO3 12](https://img.shields.io/badge/TYPO3-12-orange.svg)](https://get.typo3.org/version/12)
[![Total Downloads](https://img.shields.io/packagist/dt/skaras/skjsonlylightbox.svg)](https://packagist.org/packages/skaras/skjsonlylightbox)
[![Monthly Downloads](https://img.shields.io/packagist/dm/skaras/skjsonlylightbox.svg)](https://packagist.org/packages/skaras/skjsonlylightbox)

This is a TYPO3 extension that adds a pure Javascript lightbox for the "click to enlarge" option of content elements *text with image* and the media of tx_news. Needs fluid_styled_content as prerequisite.

Internally it uses the [GLightbox](https://biati-digital.github.io/glightbox/) lightbox implementation.

Version 0.6.2: Properly escape titles and descriptions in HTML tags. Do not allow HTML in GLightbox descriptions. Image titles and descriptions are displayed as plain text in the lightbox. Descriptions
are shown in full on mobile devices rather than shortened.


## Installation
Install and activate the extension. It requires TYPO3 12.4 through 14.x and
`fluid_styled_content`.

Choose one way to include its configuration:

- **Site sets (TYPO3 13.1+):** Add `skaras/skjsonlylightbox` to the site's
  dependencies in Site Management > Sites or `config/sites/<site>/config.yaml`.
  The set automatically includes `typo3/fluid-styled-content`.
- **Static templates:** Include Fluid Styled Content and then **JS only Lightbox -
  Main TypoScript** in the main template record.

To use the lightbox with tx_news, load its TypoScript before this extension's
site set or static template. When mixing site sets with a TypoScript template,
uncheck the template's **Clear** flags for constants and setup so the site-set
configuration is not discarded.

## Configuration
The only available configuration option is to disable the lightbox for tx_news.
Add the following TypoScript constant after the extension's configuration:
`plugin.skjsonlylightbox.usefortxnews = 0`

