The navbar has some modifications that make the dropdown menu appear on hover (in `js/bst-plus.js` plus `css/bst-plus.css`). *The Bootstrap js and css have not been changed*.

_Hovernav_ only operates for screen sizes >=768px. It doesn't operate on phones, where Bootstrap displays the navbar as as the usual dropdown menu system).

You can easily delete the _hovernav_ segments of `js/bst-plus.js` and `css/bst-plus.css` if you don't want them. Removing _Hovernav_ will not affect the functionality of _Meganav_ (except that the parent links in the navbar will no longer be followable; see below).

###_Followable_ parent links

As you probably know, Bootstrap disables the its navbar parent links – because they want you to click on the parent link and have the dropdown menu (child links) appear instead of the parent links being followed.

But in _Hovernav_ you don't have to click the parent links to make the dropdown menu appear. Therefore with this little code in `js/bst-plus.js` the navbar parent links are followable again:

```
// Restore "clickable parent links" in navbar
$('.hovernav a').click(function () {
	window.location = this.href;
});
```

**Note:** this only happens on screen sizes >= 768px when the navbar is not collapsed. For phones, the parent links are not followable.

**Note:** if you are using _Meganav_ too, this means that the 'column head child links' (i.e. the bold links) in the megamenu are also followable.