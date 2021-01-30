# Content
1. [File naming](#user-content-file-naming)
1. [Variable storage system](#user-content-variable-storage-system)
   - [Build a structure](#user-content-1-build-a-structure)
   - [Creating the variables-theme.scss file](#user-content-2-creating-the-variables-themescss-file)
      - [Implementation - Step 1](#user-content-implementation---step-1)
      - [Implementation - Step 2](#user-content-implementation---step-2)
   - [Creating the variables.scss file](#user-content-3-creating-the-variablesscss-file)
1. [Class creation rules](#user-content-class-creation-rules)
1. [Rules for creating a file structure](#user-content-rules-for-creating-a-file-structure)
1. [.csslint](#user-content-csslint)
1. [Accessibility](#user-content-accessibility)
1. [Imports](#user-content-imports)

# File naming 
1. If the file content does not compile to CSS then the file name starts with an underscore.    
**Example:**  
```
_variables.scss 
_mixins.scss 
```



# Variable storage system
## 1. Build a structure
```
styles/
  variables/
    variables-theme.scss
    variables.scss
```
**Example:**   

![variableStructure](https://github.com/MariskaS/workflowFrontEnd/blob/main/img/variableStructure.JPG) 

## 2. Creating the variables-theme.scss file  
**Descripton:** 
* Contains only colors;
* Regardless of the preprocessor used, **color variables created in pure CSS**;

<details>
<summary>Example: variables-theme.scss</summary>
<div> 

```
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

### Implementation - Step 1
Ask the designer StyleGuide. If there is no StyleGuide, build it with HTML, it will speed up and simplify the work with the application in the future. 
 
**Example [HTML StyleGuide]:**   
![Example: HTML StyleGuide](https://github.com/MariskaS/workflowFrontEnd/blob/main/gif/HTMLStyleGuide.gif)   

**Example [designer StyleGuide]:**   
![styleGuide](https://github.com/MariskaS/workflowFrontEnd/blob/main/img/styleGuide.jpg)  

### Implementation - Step 2
Write all colors from StyleGuide to `variables-theme.scss` 

**Example:** 
```
:root {
  /*
  * Design palette.
  */
  --color-white: #fff;

  --color-primary-light: #a5e4f6;
  --color-primary: #a5e4f6;
  --color-primary-dark: #0078ac;

  --color-green-light: #d0e5aa;
  --color-green: #79af03;
  --color-green-dark: #5b8a00;

  --color-orange-light: #ffe0b9;
  --color-green: #ff8b00;
  --color-green-dark: #e87c00;
  ...
}
```

**Rules:** 
1. Add prefix to all color variable names `--color` (The ide hint system works better in this case);
1. Divide your code into logical blocks with indentation;
1. Write comments where needed;   
1. Put `.` at the end of each comment `// Your comment here.` (so that the other developer understands that part of the comment has not been lost);

**Example:**   
```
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
  ...
```

## 3. Creating the variables.scss file 
**Descripton:** 
* Contains any variable except color variables - spaces(padding/margin), font sizes, fonts, etc.

<details>
<summary>Example: variables.scss</summary>
<div> 

```scss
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

**Rules:** 
1. Variable name must start with a block name like this `$card-spaces:...` or `$sidenav-width:...` (The ide hint system works better in this case);
1. Divide your code into logical blocks with indentation;
1. Write comments where needed;   
1. Put `.` at the end of each comment `// Your comment here.` (so that the other developer understands that part of the comment has not been lost);

**Example**   
```
/*
* Tabs.
*/
$tab-spaces: 0 $space-base;
$tab-head-width: 150px;
$tab-head-border: 3px;

/*
* Sidebar.
*/
$sidebar-spaces: $space-base;
$sidebar-width: 300px;
$sidebar-title-font-family: $font-family-extra-bold;
$sidebar-title-font-size: $font-size-lg;
```
...

# Class creation rules
...content here...
# Rules for creating a file structure
...content here...
# .csslint
...content here...
# Accessibility
...content here...