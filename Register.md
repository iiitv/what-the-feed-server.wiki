# Register new user

Post to `/api/register`

### Parameters

* `username` (Requested username by user)
* `password`
* `firstname`
* `lastname`
* `email`

### Returns
```js
{
    "code": INT,
    "id": INT,
    "message": STR // present in case of error
}
```
Note : `code` for no error is `200`.