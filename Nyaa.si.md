_Currently writing this page_

## Available methods
#### Import
```javascript
const {si} = require('nyaapi')
```

[si] methods:
* [search](https://github.com/Kylart/Nyaapi/wiki/Nyaa.si/#search)
* [searchAll](https://github.com/Kylart/Nyaapi/wiki/Nyaa.si/#searchAll)

### search
#### prototype
```javascript
si.search(term, n = null, opts = {})
```

`opts` may contain one of those: 
```
opts = {
  filter: 2,  # Represents the filter you want to apply to your research.
  category: '1_1'  # Represents the category you are looking for in your research.
}
```

#### Usage
There are two ways of using this method.
- 3 arguments
```javascript
si.search('HorribleSubs', 20, {
  filter: 2,
})
  .then((data) => console.log(data))
  .catch((err) => console.log(err))
```

- 1 object argument
```javascript
si.search({
  term: 'HorribleSubs',
  n: 20,
  filter: 2,
})
  .then((data) => console.log(data))
  .catch((err) => console.log(err))
```

If no `n` parameter is given, _nyaapi_ will call the `searchAll` method with the same `term` and `options`.

### searchAll
#### prototype
```javascript
si.searchAll(term, opts = {})
```

`opts` may contain one of those: 
```
opts = {
  filter: 2,  # Represents the filter you want to apply to your research.
  category: '1_1'  # Represents the category you are looking for in your research.
}
```

#### Usage
There are two ways of using this method.
- 2 arguments
```javascript
si.search('HorribleSubs', {
  filter: 2,
})
  .then((data) => console.log(data))
  .catch((err) => console.log(err))
```

- 1 object argument
```javascript
si.search({
  term: 'HorribleSubs',
  filter: 2,
})
  .then((data) => console.log(data))
  .catch((err) => console.log(err))
```
