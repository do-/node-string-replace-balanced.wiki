# Installation
```sh
npm install node-string-replace-balanced
```

# Usage
```js
const {replaceBalanced} = require ('node-string-replace-balanced')

const val = {one: 1, two: 2}

console.log (replaceBalanced ('<*~one*> and <*~two*> makes 3.'), {
  start     : '<*~',
  end       :  '*>',
  transform : name => val [name]
})

// result: '1 and 2 makes 3.'

```
# Limitations
* no character escaping is supported;
* nesting tags is not allowed.