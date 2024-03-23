`string-replace-balanced` is a CommonJS module exporting one function: `replaceBalanced`.

Given 
* an input string, 
* a pair of `start` / `end` tokens and 
* a `transform` function, 

this function returns the original text with each `${start}${_}${end}` fragment replaced with the `transform(_)` value.

# Installation
```sh
npm install string-replace-balanced
```

# Usage
```js
const {replaceBalanced} = require ('string-replace-balanced')

const 
  template = '<*~one*> and <*~two*> makes 3.',
  val = {one: 1, two: 2},
  options = {
    start     : '<*~',
    end       :  '*>',
    transform : name => val [name]
  }

console.log (replaceBalanced (template, options))

// result: '1 and 2 makes 3.'
```
# Notes
The same functionality is available via the standard [String.prototype.replaceAll()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replaceAll) method, but only with [regular expressions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/RegExp) which cause a certain performance overhead, avoidable by using `string-replace-balanced` instead.

The original purpose of this module is to scan HTML for pictures given as [Data URLs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/Data_URLs) (`"data:image ... "`), store them separately and override the corresponding links.

# Limitations
* no character escaping is supported;
* nesting tags is not allowed.