# Register new user

Post to `/api/register`

### Parameters

* `username` (Requested username by user)
* `password`
* `fname`
* `lname`
* `email`

### Returns
```js
{
    "status": INT,
    "id": INT,
    "message": STR // present in case of error
}
```
Note : `status` for no error is `200`.