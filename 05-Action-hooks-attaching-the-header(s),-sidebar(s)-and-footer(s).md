As from ver. 3.2, BST-Plus now uses action hooks to add the theme header(s), sidebar(s) and footer(s) to the 
*fallback* WordPress header, sidebar and footer. These hooks are in `functions/includes.php`.

In an effort to keep the BST-Plus theme well-organized, all the template parts are in the `includes/` folder. But this means that the normal use of `get_header();`, `get_sidebar();` and `get_sidebar();` doesn't work - because these calls look for the header(s), sidebar(s) and footer(s) in the theme root folder - and failing to find them there, these calls get their WordPress fallbacks from the `wordpress/wp-content/includes` folder.

Therefore, because BST-Plus doesn't have its header(s), sidebar(s) and footer(s) in the theme root folder, WordPress will use its fallbacks instead - and the `functions/includes.php` action hooks attach the BST-Plus parts to these. And then *some accompanying jQuery* removes these defaults from the generated HTML (see js/bst-plus.js). Therefore all that are displayed are the theme header(s), sidebar(s) and footer(s).

(*Note:* you can't use these IDs in your theme design, because the jQuery mentioned above removes them: #page, #header, #sidebar, #footer.)

###Why have we done this in BST-Plus?

(1.) So that you can use the *normal* `<?php get_header(); ?>, `<?php get_sidebar(); ?> and `<?php get_footer(); ?> calls in your templates (`index.php`, etc.).

(2.) So that you can add your own action hooks to these calls.

(3.) So that any plugin that also makes use of get_header() etc. will work exactly as it should (example: [https://wordpress.org/plugins/menu-icons/](https://wordpress.org/plugins/menu-icons/).

(4.) You can create custom template parts (e.g. `includes/header-home.php`) and call them in the normal way (e.g. in `index.php`, you would have `<?php get_header('home'); ?>`).

(5.) And this theme can remain tidy and organized, with all the template parts in the `includes/` folder.

-----

If you don't want to use these action hooks, then simply remove the line `require_once locate_template('functions/includes.php');` from `functions.php` and edit all your base templates (`index.php` etc.) so that they have:

```
<?php get_template_part('includes/header.php') ?>

... Loop ...

<?php get_template_part('includes/sidebar.php') ?>

<?php get_template_part('includes/footer.php') ?>

```