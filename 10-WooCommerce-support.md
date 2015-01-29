* You will need to install the [WooCommerce plugin](http://wordpress.org/plugins/woocommerce/).
* BST-PLus has lots of re-styling of WooCommerce as Bootstrap (see `js/bst-plus.js` and `css/bst-plus.css`). **Note:** the WooCommerce stylesheet has not been 'put out of gear'. Therefore some of the basic WooCommerce styling is implemented while others styles (e.g. buttons, form elements, message and information panels) have had their styles _over-ridden_ by Bootstrap styles. This has been accomplished mostly by using jQuery to swap WooCommerce classes for Bootstrap classes; however, some jQuery-added inline styles and some stylesheet-added button styles have also been used. (These are all easy to remove by deleting if you don't want them - see below.)
* Your website will need hyperlinks to "Shop", "My Account", "Cart" and "Checkout" e.g. in your primary menu.
* You will need to add some WooCommerce Widgets to the sidebar (at minimum, WooCommerce Cart and WooCommerce Categories)
* And, of course, you will need to add salable items to your shop, and set up your payment gateway.

Find out more about WooCommerce here: [http://www.woothemes.com/woocommerce/](http://www.woothemes.com/woocommerce/).

-----

####What if you don't want WooCommerce support?

Simply remove and delete these things that you won't be needing - and everything else will just work fine:

* **Remove:** woocommerce.php.
* **Remove:** `/functions/woocommerce-setup.php`.
* **Delete:** in /functions/setup.php, scroll to the bottom and delete the line
`add_theme_support('woocommerce');`.
* **Delete:** in `/css/bst.css`, scroll to the bottom and delete all style rules that have to do with WooCommerce.
* **Delete:** in `/js/bst.js`, scroll to the bottom and delete all jQuery code that has to do with WooCommerce.