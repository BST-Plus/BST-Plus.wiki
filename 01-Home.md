Welcome to the **BST Plus** wiki!

-----

##Optional features of BST Plus

####Bootstrap Theme included

The [Bootstrap Theme](http://getbootstrap.com/examples/theme/) is included (see `functions/enqueues.php`), because some designers like to start there when designing their own Bootstrap-based websites. 

If you are getting bored with [flat UI design](http://en.wikipedia.org/wiki/Flat_UI_Design) already, keep it, and begin your own website design from there. Alternatively, you can simply remove it by deleting (or commenting out) its enqueue. 

If you are using the WooCommerce plugin but not using the Bootstrap Theme, you will want to delete some segments from the 'Bootstrapped' WooCommerce style rules at the bottom of `css/bst-plus.css`. These segments are commented so that you can find them.

-----

####Calling jQuery from the Google CDN

In `functions/enqueues.php` there is a block of some code that calls jQuery from Google CDN when this theme is on a live website, or alternatively calls a local fallback when offline (i.e. from your WordPress installation's own jQuery). _Some developers like to depend on the Google CDN; some don't._ If this causes your site problems (e.g. goes slow) or if you prefer not to depend on the Google CDN, you can simply remove this stuff from functions/enqueues.php and instead then enqueue WordPress's onboard jQuery (see the comments in `finctions/enqueues.php` for more explanation). 

Also, some developers prefer to call `http://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js` while some prefer `//ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js` - you can choose. (Read more about this in the file functions/enqueues.php). 

-----

####WooCommerce plugin support

You will also need the [WooCommerce plugin] (http://wordpress.org/plugins/woocommerce/)).

Read more about BST Plus WooCommerce support here: [https://github.com/BST-Plus/bst-plus/wiki/WooCommerce-support](https://github.com/BST-Plus/bst-plus/wiki/WooCommerce-support)

-----

####Left and Right menus in the navbar, plus a search form

Since v.2.2 I have set up two menu positions in the Bootstrap navbar (`navbar-left` and `navbar-right`) - you can use either, or leave either empty.

I have also added a functional search form to the navbar. If you don't want it, simply go to `includes/header.php` remove the 'PHP link' to `includes/navbar-search.php` from within the navbar code.

-----

####Hovernav

A simple CSS/jQuery include that enable the Bootstrap navbar child menus (dropdowns) to appear on mouse-hover.

Read more about Hovernav here: [https://github.com/BST-Plus/bst-plus/wiki/Hovernav](https://github.com/BST-Plus/bst-plus/wiki/Hovernav)

-----

####Meganav

A simple CSS/jQuery include that creates a (responsive) mega-menu whenever there are *grand-child* links in the navbar menu.

Read more about Meganav here: [https://github.com/BST-Plus/bst-plus/wiki/Meganav](https://github.com/BST-Plus/bst-plus/wiki/Meganav)

-----

####Filters for removing WordPress classes and IDs from the navbar

In `functions/cleanup.php` there are some filters are included (but commented-out, so are inactive) for removing WordPress IDs and classes from the navbar(s).

If you would like to use these filters, then simply un-comment them to make them happen.

-----

####A few simple jQuery scripts

In `js/bst-plus.js` (which is enqueued) there are a few simple jQuery scripts. Example: Hovernav.

You can add your own scrips in the same file.

-----

####Custom comment list callback

I wanted to make the nested comments to look good, so I created this. Just delete it if you don't want it.

-----

####Bootstrap pagination for Blog index and category pages

By default, WordPress puts links to `<- Older` and `Newer->` blog posts at the bottom of index and category (and archive) pages. But I have included (and modified) a PHP function I found here:: [http://scriptsell.net/bootstrap-pagination-in-wordpress-theme/](http://scriptsell.net/bootstrap-pagination-in-wordpress-theme/), so now your pagination for older and newer posts will look something like this: ( e.g. ` 1 | 2 | 3 | Older ->`), all styled by Bootstrap.

-----

####Full-width page template

You can select this in the WordPress Page Editor **Page Attributes** panel.

-----

##Easily make BST Plus into your own theme

Find out how, here: [https://github.com/BST-Plus/bst-plus/wiki/Make-this-theme-your-own](https://github.com/BST-Plus/bst-plus/wiki/Make-this-theme-your-own)
