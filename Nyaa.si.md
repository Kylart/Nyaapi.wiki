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
si.searchAll('HorribleSubs', {
  filter: 2,
})
  .then((data) => console.log(data))
  .catch((err) => console.log(err))
```

- 1 object argument
```javascript
si.searchAll({
  term: 'HorribleSubs',
  filter: 2,
})
  .then((data) => console.log(data))
  .catch((err) => console.log(err))
```

### searchPage
#### prototype
```javascript
si.searchPage(term, p, opts = {})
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
si.searchPage('HorribleSubs', 3, {
  filter: 2,
})
  .then((data) => console.log(data))
  .catch((err) => console.log(err))
```

- 1 object argument
```javascript
si.searchPage({
  term: 'HorribleSubs',
  p: 2,
  filter: 2,
})
  .then((data) => console.log(data))
  .catch((err) => console.log(err))
```

### searchByUser
#### prototype
```javascript
si.searchByUser(user, term = '', n = null, opts = {})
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
- 4 arguments
```javascript
si.searchByUser('HorribleSubs', 'Youjo Senki', 20, {
  filter: 2,
})
  .then((data) => console.log(data))
  .catch((err) => console.log(err))
```

- 1 object argument
```javascript
si.searchByUser({
  user: 'HorribleSubs',
  term: 'Youjo Senki',
  n: 20,
  filter: 2,
})
  .then((data) => console.log(data))
  .catch((err) => console.log(err))
```
If no `n` parameter is given, _nyaapi_ will call the `searchAllByUser` method with the same parameters.

### searchAllByUser
#### prototype
```javascript
si.searchAllByUser(user, term = '', opts = {})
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
si.searchAllByUser('HorribleSubs', 'Youjo Senki', {
  filter: 2,
})
  .then((data) => console.log(data))
  .catch((err) => console.log(err))
```

- 1 object argument
```javascript
si.searchAllByUser({
  user: 'HorribleSubs',
  term: 'Youjo Senki',
  filter: 2,
})
  .then((data) => console.log(data))
  .catch((err) => console.log(err))
```

### searchByUserAndByPage
#### prototype
```javascript
si.searchByUserAndByPage(user, term = '', p = null, n = null, opts = {})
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
- 5 arguments
```javascript
si.searchByUserAndByPage('HorribleSubs', '720p', 3, 45, {
  filter: 2,
})
  .then((data) => console.log(data))
  .catch((err) => console.log(err))
```

- 1 object argument
```javascript
si.searchByUserAndByPage({
  user: 'HorribleSubs',
  term: '720p',
  p: 3,  # Page number
  n: 45,
  filter: 2,
})
  .then((data) => console.log(data))
  .catch((err) => console.log(err))
```