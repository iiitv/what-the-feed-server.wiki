## Login

Post to `/api/login`

#### Parameters

* `username`
* `password`

#### Returns

```json
{
    "code": INT,
    "username": STR,
    "id": INT,
    "firstname": STR,
    "lastname": STR,
    "email": STR,
    "subscriptions": [
        {
            "subsid": INT,
            "searchparam": STR,
            "links": [
                {
                    "url": STR,
                    "pid": INT,
                    "name": STR,
                    "network": STR
                },
              ]
        },
    ]
}
```


