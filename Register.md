# Register new user

Post to `/api/register`

### Parameters

* `username` (Requested username by user)
* `password`
* `fname`
* `lname`
* `email`

### Returns
```json
{
    "status": INT,
    "error": STR
}
```
Note : `status` for no error is `200`.