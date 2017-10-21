## Disclaimer
Please check out the official [nyaa.pantsu.cat's api documentation](https://nyaa.pantsu.cat/apidoc) for all the available options for each methods.

All the results given by _nyaapi_ are as described in the corresponding method on the nyaa pantsu's api.

If you find any encounter problem, do no hesitate to post an issue in the [issue section](https://github.com/Kylart/Nyaapi/issues).

## Available methods
#### Import
```javascript
const {pantsu} = require('nyaapi')
```

[Pantsu] methods:
* [search](https://github.com/Kylart/Nyaapi/wiki/Nyaa.pantsu.cat/#search)
* [searchAll](https://github.com/Kylart/Nyaapi/wiki/Nyaa.pantsu.cat/#searchAll)
* [infoRequest](https://github.com/Kylart/Nyaapi/wiki/Nyaa.pantsu.cat/#infoRequest)
* [upload](https://github.com/Kylart/Nyaapi/wiki/Nyaa.pantsu.cat/#upload)
* [update](https://github.com/Kylart/Nyaapi/wiki/Nyaa.pantsu.cat/#update)
* [login](https://github.com/Kylart/Nyaapi/wiki/Nyaa.pantsu.cat/#login)
* [checkUser](https://github.com/Kylart/Nyaapi/wiki/Nyaa.pantsu.cat/#checkUser)
* [checkHeader](https://github.com/Kylart/Nyaapi/wiki/Nyaa.pantsu.cat/#checkHeader)

### search
#### prototype
```javascript
pantsu.search(term, n = null, opts = {})
```
The `opts` parameter accepts every parameter just as the docs says.

#### Usage
There are two ways of using this method.
- 3 arguments
```javascript
pantsu.search('HorribleSubs', 20, {
  order: true,
  sort: '4'
})
  .then((data) => console.log(data))
  .catch((err) => console.log(err))
```

- 1 object argument
```javascript
pantsu.search({
  term: 'HorribleSubs',
  n: 20,
  order: true,
  sort: '4'
})
  .then((data) => console.log(data))
  .catch((err) => console.log(err))
```

If no `n` parameter is given, _nyaapi_ will call the `searchAll` method with the same `term` and `options`.

### searchAll
#### prototype
```javascript
pantsu.searchAll(term, opts = {})
```
The `opts` parameter accepts every parameter just as the docs says.

#### Usage
There are two ways of using this method.
- 2 arguments
```javascript
pantsu.searchAll('HorribleSubs', {
  order: true,
  sort: '4'
})
  .then((data) => console.log(data))
  .catch((err) => console.log(err))
```

- 1 object argument
```javascript
pantsu.searchAll({
  term: 'HorribleSubs',
  order: true,
  sort: '4'
})
  .then((data) => console.log(data))
  .catch((err) => console.log(err))
```

### infoRequest
#### prototype
```javascript
pantsu.infoRequest(id)
```

#### Usage
```javascript
pantsu.infoRequest(537126)
  .then((data) => console.log(data))
  .catch((err) => console.log(err))
```

### checkUser
#### prototype
```javascript
pantsu.checkUser(id)
```

#### Usage
```javascript
pantsu.checkUser(12035)
  .then((data) => console.log(data))
  .catch((err) => console.log(err))
```

### checkHeader
#### prototype
```javascript
pantsu.checkHeader(id)
```

#### Usage
```javascript
pantsu.checkHeader(my_id)
  .then((data) => console.log(data))
  .catch((err) => console.log(err))
```

### login
#### prototype
```javascript
pantsu.login(credentials)
```

#### Usage
```javascript
pantsu.login({
  username: 'my_super_username',
  password: 'my_super_secret_password'
})
  .then((data) => console.log(data))
  .catch((err) => console.log(err))
```

### upload
#### prototype
```javascript
pantsu.upload(opts)
```
The `opts` parameter accepts every parameter just as the docs says.

#### Usage
There are two ways of using this method.
```javascript
pantsu.upload({
  token: 'my_token',
  username: 'my_super_username',
  magnet: '<magnet_hash>',  # Only if you want to upload via a magnet!
  torrent: '<absolute_path_to_file>',  # Only if you want to upload a torrent file!
})
  .then((data) => console.log(data))
  .catch((err) => console.log(err))
```

### update
#### prototype
```javascript
pantsu.update(opts)
```
The opts parameter accepts every parameter just as the docs says.


#### Usage
There are two ways of using this method.
```javascript
pantsu.update({
  token: 'my_token',
  username: 'my_super_username',
  id: '<Torrent ID>',
  name: 'A new name',
  ...otherOptions...
})
  .then((data) => console.log(data))
  .catch((err) => console.log(err))
```