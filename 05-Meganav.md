The navbar has some modifications that enable **child links and grandchild links** to be shown in a **megamenu** (in `js/bst-plus.js` plus `css/bst-plus.css`). 

Meganav is **responsive**. Explanation:

* For screen sizes < 768px, _meganav_ detects those dropdowns containing grandchild links and displays them differently: the child links are set `font-weight: bold` while their corresponding grandchild links are set `font-weight: normal` and with added left margin.
* For screen sizes >= 768px (with the navbar in menubar mode), all _dropdowns with child links and grandchild links_ are displayed as a _full-width megamenu_. Meanwhile, dropdowns not containing grandchild links are displayed in the normal Bootstrap style.
* In the megamenu: child links are displayed horizontally in bold, as heads of columns containing their respective grandchild links.
* If the megamenu content is too wide for a grid width (e.g. in medium screen sizes), then the content will scroll horizontally.

You can easily delete the _meganav_ segments of `js/bst-plus.js` and `css/bst-plus.css` if you don't want them. Removing _meganav_ will not affect the functionality of _hovernav_.