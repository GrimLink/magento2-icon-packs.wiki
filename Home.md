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

## Bag icon

Each icon pack* also includes a custom icon for the bag.

To use this icon.
Add them to the theme as a variable or change the default value of the icon cart.

```less
@icon-bag: "\e700";
// Or replace the icon cart variable
@icon-cart: "\e700";
```

## Custom icons

> ⚠️ Work in progress!

---

_*Except the Core icons M2-Blank and M2-Luma_