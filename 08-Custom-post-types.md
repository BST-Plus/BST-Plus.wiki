Included in BST plus is an example custom post type called "Resource".

You can modify it by following the instructions in the **comments** within `functions/custom-post-type-resource.php`. You will also need to rename (and modify) `single-resource.php` and `includes/loops/content-resource.php`.

You can replicate-and-rename these three PHP files above if you want more than one custom post type.

-----

#### What if you don't want my example custom post type?

Simply delete (or comment out) the `require_once` line linking to this file within `functions.php`. And then delete the three files mentioned above.