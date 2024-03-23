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
const TokenReplacer = require ('string-replace-balanced')

const 
  template = '<*~one*> and <*~two*> makes 3.',
  val = {one: 1, two: 2},

const rpl = new TokenReplacer ({
  start     : '<*~',
  end       :  '*>',
  transform : name => val [name]
})

// or 

const rpl = new (class extends TokenReplacer {
  get start  () {return '<*~'}
  get end    () {return '*>'}
  transform (_) {return val [_]}
})

console.log (rpl.process (template))

// result: '1 and 2 makes 3.'
```
# Notes
The same functionality is available via the standard [String.prototype.replaceAll()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replaceAll) method, but only with [regular expressions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/RegExp) which cause a certain performance overhead, avoidable by using `string-replace-balanced` instead.

The original purpose of this module is to scan HTML for pictures given as [Data URLs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/Data_URLs) (`"data:image ... "`) and to store them separately overriding the corresponding links.

# Limitations
No character escaping is supported: `start` and `end` are always considered tag delimiters and cannot be isolated with `/*...*/`, `<![CDATA[...]]>` nor whatever alike.

Nested tags are not allowed: each `start` is expected to be closed with the nearest `end`.

The balance is not enforced though. For example, multiple `end` tokens may occur in a row — they will be copied into the result as is without reporting an error.