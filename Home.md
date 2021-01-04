Welcome to the magento2-icon-packs wiki.

## Sort icons

Each icon pack* also includes a custom icon for the sort up and sort down.

To use these icons.
Add them to the theme as a variable.

```less
@icon-sort-up: "\e710";
@icon-sort-down: "\e711";
```

And edit the `Magento_Catalog/web/css/source/module/_toolbar.less`.
In here change the `.sorter-action { .lib-icon-font(@icon-arrow-up); }` with `@icon-sort-up`.
And change down here the `.sort-desc:before { @icon-arrow-down }` with `@icon-sort-down`.

_*Except the Core icons M2-Blank and M2-Luma_

## Bag icon

Each icon pack* also includes a custom icon for the bag.

To use this icon.
Add this to the theme as a variable or change the default value of the icon cart.

```less
@icon-bag: "\e700";
// Or replace the icon cart variable
@icon-cart: "\e700";
```

_*Except the Core icons M2-Blank and M2-Luma_

## Phone icon

Each icon pack* also includes a custom icon for the phone.

To use this icon.
Add this to the theme as a variable.

```less
@icon-phone: "\e705";
```

_*Except the Core icons M2-Blank and M2-Luma_

## Custom icons

Need another icon pack than what I offer.
Well you can make this yourself using the same tool Magento used to build their own icon font family.

> Little tip.
> Use the icon font family as a base for the icons used many times through the theme.
> And use inline svg icons for less used icons.

First make sure the icon pack you are porting to a font is using svg icon with fill.
Svg icons with stroke build will not work in Icomoon we will be using here.

1. First download one of the `selection.json` files as template.
2. Get all the icons from icon pack you are using from.
3. Go to the Icomoon app.
4. Import the `selection.json` with all its settings.
5. Change to icon edit mode.
6. Open a icon and replace the svg with the svg from your icon pack.
   _This will keep the unicode from the original icon,_
   _making the icon a true drop in replacement._
7. Keep doing this until all icons are replaced.
8. Double check if the icons fit correctly with the size of the original icon pack. And if not correct it.
9. Export the icon.
   If you added more new icons also update the unicode.
   Similar to the bag and sort icons.
10. If using the free version also create a woff2 version via a online tool of cli tool.
11. Add the icons to your theme and done.

You can also create a PR if you have a icon pack suggestion 😉

## Support Blank Theme

When this package released I also added support for the Blank theme icons.
But these icon packs are harder to make.

Since Magento used wierd extra space on some icons and not on others.
This requires extra work to get the spacing right.
Since some icons have more white space than others.
Which is weird since this forces the use of the negative margin tricks or positioning,
to get a consistent look.

So any new icon pack will be made first based on the Luma icons.
And if the icon pack is easy to port.
It will also support a Blank later in the line.

## Feather Icons

The Feather icons don't play nice with font generators.
So for this reason I have used some other libraries that offer the Feather icons as font file or as fill svg.
To build the icon pack.

But there are also some icons are not from the original icon pack.
The star and pointer both are from the Bootstrap 5 icons instead.
The star fill and pointer doesn't exists in the Feather icons library.
And the icons from Bootstrap 5 are very close in style.
