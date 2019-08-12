# Jumbo Jekyll Theme (v5.6.0)

This is an open source Jekyll theme built for use on the Linaro Jekyll static websites. This project aims to unify the styles and components of Linaro static websites and make it easier to replicate and deploy a new static site with enterprise features and quality.

## Demo Sites

Official Theme Demo: [http://jumbojekyll.co.uk/](http://jumbojekyll.co.uk/)

__Websites using the theme__:

* [96Boards.org](https://www.96boards.org)
* [Linaro.org](https://www.linaro.org)
* [OP-TEE.org](https://www.op-tee.org)
* [DeviceTree.org](https://www.devicetree.org)
* [TrustedFirmware.org](https://www.trustedfirmware.org/)
* [Connect.linaro.org](https://connect.linaro.org)

## Features

A few of the main features that this theme offers:

* __Lazy loading__ of images using the [lazysizes.js/ls.unveilhook.js](https://github.com/aFarkas/lazysizes) libraries
* Diverse page header options including options for a _video_ background, lazy loaded _background image carousel_, _responsive background image_ or _breadcrumb_ header
* JQuery [Double Scroll](https://github.com/avianey/jqDoubleScroll) tables using the doubleScroll css class
* sticky-tab-bar Jekyll include (affixed on scroll)
* _Nav.yml_ data file for navigation bar setup
* _footer.yml_ data file for page footer setup
* Optional _"Edit me on GitHub"_ buttons (useful for OSS projects)
* _Universal Navbar_ (useful feature for a group of related websites)
* _jekyll-assets_ currently used for the concatenation/minfication of javascript pacakges (soon to be using a gulpfile)
* _jekyll-responsive-image_ plugin for generating resized images upon site build (soon to be using _jekyll-picture-tag_ plugin for webp support)
* _jekyll-data_ to override the settings/configuration defaults added to the theme.
* _flow_ layout - the simplest way to create responsive and awesome static website pages without knowing any code (works well with a Jekyll CMS such as [CloudCannon](https://cloudcannon.com))
* SASS support from the [built-in sass](https://jekyllrb.com/docs/assets/) support from Jekyll
* Open links to an external website in a new tab (javascript snippet)
* Open links to an external website in a new tab (javascript snippet)
* _Copy to clipboard_ javascript snippet for blog post code blocks
* _Paginated blog_ using [_jekyll-paginate-v2_](https://github.com/sverrirs/jekyll-paginate-v2) plugin
* Netlify CMS support for the "flow" layout and website config files i.e settings.yml, nav.yml, footer.yml

### CSS / Fonts

* [Bootstrap 3](https://getbootstrap.com/docs/3.3/) (migrating to [v4](https://getbootstrap.com/) asap)
* [SASS](https://sass-lang.com/) based styles
* Page specific css packages (you can specify the name of a `css-package` in the frontmatter of page)
* [FontAwesome 4.7](https://fontawesome.com/v4.7.0/icons/) included
* [Lato](https://fonts.google.com/specimen/Lato) Google font statically included

### Javascript

* [jQuery JavaScript Library](https://jquery.com/) v3.3.1
* [clipboard.min.js](https://clipboardjs.com/)
* [cookieconsent.js](https://github.com/osano/cookieconsent)
* [boostrap-multiselect.js](https://github.com/davidstutz/bootstrap-multiselect) * see use in theme [here](https://www.96boards.org/products/compare/)
* [jquery.doubleScroll.js](https://github.com/avianey/jqDoubleScroll) (for adding a horizontal scrollbar to documentation tables)
* [lazysizes.js / ls.unveilhook.js](https://github.com/aFarkas/lazysizes) (lazyloading of image/picture elements and css background images)
* [featherlight.js](https://noelboss.github.io/featherlight/) (ultra-lightweight lightbox)

## Contributions

We happy to consider any contributions that you may have whether bugfixes/features. Please submit a pull request with your changes and we will take a look.
