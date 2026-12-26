# skjsonlylightbox

This is a TYPO3 extension that adds a pure Javascript lightbox for the "click to enlarge" option of content elements *text with image* and the media of tx_news. Needs fluid_styled_content as prerequisite.

Internally it uses the [GLightbox](https://biati-digital.github.io/glightbox/) lightbox implementation.

Version 0.6.2: Properly escape titles and descriptions in HTML tags. Do not allow HTML in GLightbox descriptions. Image titles and descriptions are displayed as plain text in the lightbox. Descriptions
are shown in full on mobile devices rather than shortened.


## Installation
Activate the extension and add it's static template to your main template record. Make sure fluid_styled_content is installed.

**If you want to use it also for tx_news, make sure to add the static template *after* the tx_news template.**

## Configuration
The only available configuration option is to disable the lightbox for tx_news. Add the following constant 
`plugin.skjsonlylightbox.usefortxnews = 0`

