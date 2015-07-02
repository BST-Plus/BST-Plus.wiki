## BST (parent of BST-Plus)
-----

#### ver.3.6.2. (2 Jul 2015)
* Fixed meganav after a previous change broke it (i.e. allowed the Walker to show 3 levels in the navbar menus). Also improved the CSS for meganav.

#### ver.3.6.1 (21 May 2015)
* Removed the filter to remove the comment author website link (which I had coped from http://www.wpsquare.com/remove-comment-author-website-link-wordpress/). I removed it because it was throwing these debug notices on every comment added by the administrator while logged in as administrator (i.e. comments that would not have a $comment_ID):

```
Notice: Trying to get property of non-object in .../wp-includes/comment-template.php on line 26

Notice: Trying to get property of non-object in .../wp-includes/comment-template.php on line 285
```

#### ver.3.6 (13 May 2015)
* Update: Bootstrap 3.3.4, jQuery 1.11.3, Modernizr 2.8.3.
* Added `class="no-js"` to the `html` tag of `includes/header.php` - for Modernizr.

#### ver.3.5.1 (23 Mar 2015)
* Fixed error in both `includes/loops/content.php` (line 22) and `includes/loops/content-single.php` (line 16). (Was `class="text-muted" class="author"`. Is now `class="text-muted author"`.)

#### ver.3.5 (18 Mar 2015)
* Switched to using [Edward McIntire's **wp_bootstrap_navwalker**](https://github.com/twittem/wp-bootstrap-navwalker) extension in `functions/navbar.php` – because some users were seeing an error message while debugging.
* Added a script to *Hovernav* (in `js/bst-plus.js`) that removes dropdowns "data-toggle" for screens >= 768, and restores it for small screens after resize. This is necessary for some users, if they have a highly complicated _mega-menu_. This script rectifies this problem: when a visitor clicked on a parent link, the grand-child links were disappearing from the open mega-menu.

#### ver.3.4.1 (6 Mar 2015)
* Changed the enqueue to insert modernizr.js into the header (instead of into the footer, as before 3.4.1).
* Removed respond.js (i.e. no longer supporting IE 6-8).

#### ver.3.4 (2 Mar 2015)
* Reconfigured the `bst_plus_woomenucart()` function in **woocommerce_setup.php** to insert the Cart items and subtotal cost into navbar-upper-right.

#### ver.3.3 (9 Feb 2015)
* Added a little code to the **Hovernav** JS (jQuery script) enabling parent link in the Bootstrap navbar to be **clickable**. (This also makes clickable the 'column head child links' (i.e. the bold links) in **Meganav**.)

#### Ver 3.2 (5 Feb 2015)
* Updated to Bootstrap 3.3.2 and jQuery 1.11.2

#### Ver 3.1.1 (30 Jan 2015)
* Fixed a typo in the bst-options.php which caused the APF settings to not load.

#### Ver 3.1 (26 Jan 2015)
* Changed headers of widgets to h4 on advice, to improve SEO.
* Added wp_link_pages(); to `includes/loops/content-single.php` and to `includes/loops/content-page.php` (forgot to add this before) - so now blog posts and pages can be split into multiples using `<!--nextpage-->` (i.e., so that now WordPress will add in the pagination links).

#### Ver 3.0 (21 Jan 2015)
* The BST-Plus project has been disontinued at https://github.com/SimonPadbury/bst-plus/ and moved to a new repository - [https://github.com/BST-Plus/bst-plus/](https://github.com/BST-Plus/bst-plus/).
* Added support for _Admin Page Framework_ (Ciaran Whelan).

#### Ver 2.4 (16 January 2015)
* Added custom post type ("Resources").

-----

## BST-Plus moved to a new repository

#### Ver 2.3 (03 Jan 3 2015)
* Added support for THA action hooks (Ciaran Whelan).

#### Ver 2.2 (29 Dec 2014)
* Improved pagination for blog index and category pages.

#### Ver 2.0 (20 Nov 2014)
* **BST** - restored to a _simple_ WordPress/Bootstrap starter theme.
* **BST-Plus** - hovernav, meganav, WooCommerce support, and more.
The projects will go forward sharing the same base (= BST).

#### Ver 2.1 (17 Dec 2014)
* Improved navbar by adding in another menu position (so now left and right).

-----

##Project is split into two

#### Ver 1.9
* Improved CSS and JS "Bootstrap overwrites" for WooCommerce pages.

#### Ver 1.8
* Updated to Bootstrap 3.3.1.

#### Ver 1.7 (9 Oct 2014)
* Added Meganav - a responsive navbar mega-menu (helpful for WooCommerce shops).

#### Ver 1.6
* Added full-width page template.

#### Ver 1.5 (02 Jul 2014)
* Updated to Bootstrap 3.2.0.
* Added WooCommerce support.

#### Ver 1.2 (04 Oct 2013)
* Minor improvements, typo fixes, etc.

#### Ver 1.0 (27 Sep 2013)
* BST theme created.