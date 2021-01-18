[Google Example](https://google.github.io/styleguide/jsguide.html) 

# Content
1. [Formatting](#user-content-formatting)
1. [JsDoc](#user-content-jsdoc)
   - [Method and function comments](#user-content-method-and-function-comments)
1. [Imports](#user-content-imports)
1. [.eslint](#user-content-eslint)

# Formatting
_...content here..._

# JsDoc
An example of a function description - [read more JsDoc](https://jsdoc.app/tags-param.html)

### Method and function comments

**wrong:**

```js
/*Own implementation of .map().*/
Array.prototype.myMap = function (cb) {
    const arr = this;
    const newArr = []

    for (let i = 0; i < arr.length; i++) {
        newArr.push(cb(arr[i], i, arr))
    }

    return newArr;
}
```

**right:**

```js
/**
 * myMap - own implementation of .map().
 * @param {function} cb - callback(currItem, idx, arr).
 * @returns {Array} new array.
 */
Array.prototype.myMap = function (cb) {
    const arr = this;
    const newArr = []

    for (let i = 0; i < arr.length; i++) {
        newArr.push(cb(arr[i], i, arr))
    }

    return newArr;
}
```

# Imports
**wrong:**
```js
import React, {useState, useEffect} from 'react'
import Hero from '../../components/Hero'
import axios from 'axios'
import ANTONIO_PIC from '../../images/Antonio_Pic.jpg'
import {Link} from 'react-router-dom'
import Loading from '../../components/Loading'
import ShowMore from 'react-show-more'
import LinkedinIcon from 'mdi-react/LinkedinIcon'
```

**right:**    
You do not need to insert comments as shown in the example, they are here just to explain how to group.
```js
// Vital packages for your component to work.
import React, {useState, useEffect} from 'react'
import axios from 'axios'

// Additional packages.
import {Link} from 'react-router-dom'
import ShowMore from 'react-show-more'

// Custom components created within this project
import Loading from '../../components/Loading'
import Hero from '../../components/Hero'

// Then everything else, the groups are separated by blank lines.
// Icons to icons and pictures to pictures, etc.
import LinkedinIcon from 'mdi-react/LinkedinIcon'

import profileImg from '../../images/Antonio_Pic.jpg'

import '../../styles/pages/team.scss'
```

## .eslint
Use [eslint-config-google](https://github.com/google/eslint-config-google)
```js
{
  "parser": "babel-eslint",
  "env": {
    "es6": true,
    "browser": true,
    "node": true
  },
  "rules": {
    "semi": "off",
    "operator-linebreak": "off",
    ...
  },
  "extends": ["eslint:recommended", "google"]
}
```