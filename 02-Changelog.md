## BST (parent of BST-Plus)
-----

#### Ver 1.0 (27 Sep 2013)
* BST theme created.

#### Ver 1.2 (04 Oct 2013)
* Minor improvements, typo fixes, etc.

#### Ver 1.5 (02 Jul 2014)
* Updated to Bootstrap 3.2.0.
* Added WooCommerce support.

#### Ver 1.6
* Added full-width page template.

#### Ver 1.7 (9 Oct 2014)
* Added Meganav - a responsive navbar mega-menu (helpful for WooCommerce shops).

#### Ver 1.8
* Updated to Bootstrap 3.3.1.

#### Ver 1.9
* Improved CSS and JS "Bootstrap overwrites" for WooCommerce pages.

-----

##Project is split into two

#### Ver 2.0 (20 Nov 2014)
* **BST** - restored to a _simple_ WordPress/Bootstrap starter theme.
* **BST-Plus** - hovernav, meganav, WooCommerce support, and more.
The projects will go forward sharing the same base (= BST).

#### Ver 2.1 (17 Dec 2014)
* Improved navbar by adding in another menu position (so now left and right).

#### Ver 2.2 (29 Dec 2014)
* Improved pagination for blog index and category pages.

#### Ver 2.3 (03 Jan 3 2015)
* Added support for THA action hooks (Ciaran Whelan).

#### Ver 2.4 (16 January 2015)
* Added custom post type ("Resources").

-----

## BST-Plus moved to a new repository

#### Ver 3.0 (21 Jan 2015)
* The BST-Plus project has been disontinued at https://github.com/SimonPadbury/bst-plus/ and moved to a new repository - [https://github.com/BST-Plus/bst-plus/](https://github.com/BST-Plus/bst-plus/).
* Added support for _Admin Page Framework_ (Ciaran Whelan).

#### Ver 3.1 (26 Jan 2015)
* Changed headers of widgets to h4 on advice, to improve SEO.
* Added wp_link_pages(); to `includes/loops/content-single.php` and to `includes/loops/content-page.php` (forgot to add this before) - so now blog posts and pages can be split into multiples using `<!--nextpage-->` (i.e., so that now WordPress will add in the pagination links).

#### Ver 3.2 (29 Jan 2015)
* Added some action hooks here (`functions/includes.php`) to attach `includes/header.php`, `includes/sidebar.php` and `includes/footer.php` to the ancient WordPress fallback header, sidebar and footer. This means that now the _normal_ `<?php get_header(); ?>` etc. can be used in the base templates (`index.php`) etc. (The WordPress fallbacks are removed from the generated HTML by two lines of jQuery in `js/bst-plus.php`.)

#### Ver 3.2.1 (30 Jan 2015)
Fixed a typo in the bst-options.php which caused the APF settings to not load.