# About
**N-ui-dity** is a library made for **Angular v17+**, that aims to provide **advanced features without any styling**.  
In other words, we do the heavy lifting, and you put make-up on it !

At the time of writing, I am working alone on it, so please bear that in mind when creating issues or discussions.  
The library is open-source (and free), which means I do not put food on the table thanks to it.  
I have a job on the side and I give priority to it, like any sane human would do.

You can support my work with donations or inquiries for designs, which would help immensely.  
If your company uses N-ui-dity for commercial purposes, consider asking them for a donation !  
*(Or a donation masked as an inquiry for taxes write-offs, but 🤫)*

# Installation

```bash
# Interactive mode (preferred)
npx ng add @mgxdev/nuidity

# Help 
npx ng add @mgxdev/nuidity --help

# One-time command
npx ng add @mgxdev/nuidity -p your_project -t
```

Using the schematic will just add the package to your dependencies.  
If you choose to use your own theme, it will also create all required files, and update your app to use them.

**Important note :** Angular is opinionated, and so is N-ui-dity : schematics work when you use Angular like it's intended to !

If that happens without you noticing, here are the steps the schematic is taking : 

- Add a `stylePreprocessorOptions` to your project, referencing the `theming` folder it created
- Adding `@use 'core';` to your `styles.scss`
- Adding `@include core.applyTheme;` to your `styles.scss`
- Adding an import from `theming/nuidity.config.module` to your `app.module.ts`/`app.config.ts`
  - Adding `NuiConfigModule` to the `imports` of `app.module.ts`, 
  - Adding `provideNuidityConfig()` to the `providers` of `app.config.ts`

# Updating N-ui-dity

At the time of writing, there is no `update` schematic on the library.  
The library will probably not be used yet, so I don't see the point of writing them for now.

In the wiki, there is a `CHANGELOG` page that will contain all new CSS classes that are added to the library, along with the configurations for the corresponding features. 

You are required (for now) to add them by hand to your custom themes. Thank you for your cooperation on that matter !

## Semantic versioning

- `0.0.1` → You have nothing to worry about (bugs have been fixed)
- `0.1.0` → Look at the changelog (new features have dropped)
- `0.1.0` → Look at the changelog, update your code (breaking changes have been introduced)
