# Basics

When you install the library, a `theming` folder is created in your project's root directory (next to `src` & `assets`).  
It contains all theming files and all of the classes available at the library's version.

All of your theme styles should end up in this folder, in the corresponding files. 

All files are linked to each other already, so you can directly use them. For instance : 

```scss
@include mixins.myMixin {
  color: vars.$myColorVar;
}
```

All `features` files are imported into `_core.scss`, which then calls all `core` mixins to include them in its own mixin.

You can nest/group/split/move classes as much as you want or need to.  
But keep in mind that in case of using `update` schematics, you might not get the update correctly.  
Try keeping your classes in the dedicated file, and trying keeping them whole, for instance : 

```scss
// ✓ No problem
.nui-icon-button {}
.nui-flat-button {} 

// ⚠ Problem
.nui {
  &-icon-button {}
  &-flat-button {}
}

// _buttons.scss
// ✓ No problem
.nui-icon-button {}

// _overlays.scss
// ⚠ Problem
.nui-icon-button {}

```

# Multiple themes per application

If you want to add multiple themes to an application, simply rename the `theming` folder and re-run the `add` shcematic (or just copy/paste the folder).

Keep in mind, you have to also update the `stylePreprocessorOptions` of your projects, and use the theme you want in your `styles.scss`

# SCSS partials

[What is a partial ?](https://sass-lang.com/guide/#partials)

All theming files are partials : they are not included in the final bundle.

That means you do not need to remove the files you do not use, nor do you need to remove their `@include` rule in `_core.scss`.

You are by all means *not prohibited to*, I simply advise against it.

# Adding new classes after an update

If the `update` schematic is not implemented, or did not work, refer to the `Changelog` page of the Wiki to get all the new classes that have been implemented.

**It is advised not to rename anything into `features` files, so that the `update` schematic can work seamlessly.**

# CSS specificity

[What is CSS specificity ?](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity)

By default, the library is shipped with the less amount of CSS that it needs.  
It's mostly `display: block;` on custom HTML elements. 

The overall specificity of the `core` mixin is `0-0-1`, and can rarely go up to `0-1-0`.

When you install the custom theme, the specificity ranges from `0-0-1` to `0-3-1`. Keep that in mind if you need to override some styles.  
*(Avoid using `!important`, we've evolved from monkeys a long time ago)*

If you want more control over the specificity, you can use [CSS `@layer`s](https://developer.mozilla.org/en-US/docs/Web/CSS/@layer) to control how the cascading works.