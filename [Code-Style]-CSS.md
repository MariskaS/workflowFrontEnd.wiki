# Variable storage system
## 1. Create a structure in the project
```
styles/
  variables/
    variables-theme.scss
    variables.scss
```
**Example:**   

![variableStructure](https://github.com/MariskaS/workflowFrontEnd/blob/main/img/variableStructure.JPG) 

**variables-theme.scss**
* Contains only colors;
* Regardless of the preprocessor used, **color variables created in pure CSS**;

<details>
<summary>Example: variables-theme.scss</summary>
<div> 

```css
:root {
  /*
  * Design palette.
  */
  --color-primary: #3864af;
  --color-primary-dark: #0542a9;

  --color-gray-light: #f2f2f2;
  --color-gray: #dedede;
  --color-gray-dark: #717171;
  --color-gray-darker: #212121;

  --color-white: #fff;

  /*
  * Body.
  */
  --body-color: var(--color-gray-darker);
  --body-bg: var(--color-white);

  /*
  * Buttons.
  */
  // Primary.
  --btn-primary-color: var(--color-white);
  --btn-primary-border: var(--color-primary);
  --btn-primary-bg: var(--color-primary);

  --btn-primary-color--action: var(--color-white);
  --btn-primary-border--action: var(--color-primary-dark);
  --btn-primary-bg--action: var(--color-primary-dark);

  // Secondary.
  --btn-secondary-color: var(--color-primary);
  --btn-secondary-border: var(--color-primary);
  --btn-secondary-bg: transparent;

  --btn-secondary-color--action: var(--color-white);
  --btn-secondary-border--action: var(--color-primary);
  --btn-secondary-bg--action: var(--color-primary);

  /*
  * Inputs.
  */
  --input-color: var(--body-color);
  --input-border: var(--color-gray);
  --input-bg: transparent;
  --input-border--action: var(--color-primary);
...
}
```

**Example of usage:**   
```css
body {
  color: var(--body-color);
  background-color: var(--body-bg);
...
}
```

</div>
</details>

**variables.scss**    
* Contains any variable except color variables - spaces(padding/margin), font sizes, fonts, etc.

<details>
<summary>Example: variables.scss</summary>
<div> 

```css
/*
* Font.
*/
$font-family-extra-bold: 'Proxima Extra Bold', Arial, sans-serif;
$font-family-bold: 'Proxima Bold', Arial, sans-serif;
$font-family-regular: 'Proxima Reg', Arial, sans-serif;

$font-size-lg: 24px;
$font-size-md: 16px;
$font-size-base: 14px;

/*
* Body.
*/
$body-font-size: $font-size-base;
$body-font-family: $font-family-regular;

/*
* Screens.
*/
$screen-sx: 640px;
$screen-md: 780px;
$screen-lg: 1200px;

/*
* Z-index.
*/
$z-index-dropdown: 2;
$z-index-sidebar: 3;

/*
* Border Radius.
*/
$border-radius-base: 2px;

/*
* Spaces.
*/
$space-base: 16px;
$space-base-double: $space-base*2;
$space-base-half: $space-base/2;
$space-small: $space-base/4;

/*
* Controls (use for input || selector || buttons).
*/
$control-height: 40px;
$control-spaces: $space-small $space-base;

/*
* Buttons.
*/
$btn-height: $control-height;
$btn-spaces: $control-spaces;
$btn-font-family: $font-family-bold;
$btn-icon-space: $space-small;

/*
* Search Input.
*/
$search-height: $control-height;
$search-spaces: $control-spaces;
$search-icon-spaces: $space-base;

/*
* Sidebar.
*/
$sidebar-spaces: $space-base;
$sidebar-width: 300px;
$sidebar-title-font-family: $font-family-extra-bold;
$sidebar-title-font-size: $font-size-lg;
```

</div>
</details>

# Class creation rules
...content here...
# Rules for creating a file structure
...content here...
# .csslint
...content here...
# Accessibility
...content here...
# Code Commenting
...content here...