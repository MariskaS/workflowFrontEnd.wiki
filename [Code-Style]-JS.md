# JsDoc
An example of a function description - [read more JsDoc](https://jsdoc.app/tags-param.html)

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