The navbar has some modifications that enable **child links and grandchild links** to be shown in a **megamenu** (in `js/bst-plus.js` plus `css/bst-plus.css`). 

Meganav is **responsive**. Explanation:

* For screen sizes < 768px, _meganav_ detects those dropdowns containing grandchild links and displays them differently: the child links are set `font-weight: bold` while their corresponding grandchild links are set `font-weight: normal` and with added left margin.
* For screen sizes >= 768px (with the navbar in menubar mode), all _dropdowns with child links and grandchild links_ are displayed as a _full-width megamenu_. Meanwhile, dropdowns not containing grandchild links are displayed in the normal Bootstrap style.
* In the megamenu: child links are displayed horizontally in bold, as heads of columns containing their respective grandchild links.
* If the megamenu content is too wide for a grid width (e.g. in medium screen sizes), then the content will scroll horizontally.

You can easily delete the _meganav_ segments of `js/bst-plus.js` and `css/bst-plus.css` if you don't want them. Removing _Meganav_ will not affect the functionality of _Hovernav_.

###_Hovernav_ makes the _Meganav_ parent links followable

As you probably know, Bootstrap disables the its navbar parent links – because they want you to click on the parent link and have the dropdown menu (child links) appear instead of the parent links being followed.

But _Hovernav_ has some JS (jQuery script) in `js/bst-plus.js` that makes the navbar parent links followable again.

If you are using both _Hovernav_ and _Meganav_, this will also make the 'column head child links' (i.e. the bold links) in the megamenu to be followable. 

**Note:** this only happens on screen sizes >= 768px when the navbar is not collapsed. For phones, the parent links (and bold child links) are not followable.

To set up a mega-menu in WordPress, simply use the menu builder in the normal way, dragging menu items to the right until you have sub-sub-menus, e.g.

```
Parent link 1
Parent link 2
	Child link 2.1
		Grandchild link 2.1.1
		Grandchild link 2.1.2
		Grandchild link 2.1.3
	Child link 2.2
Parent link 3
```