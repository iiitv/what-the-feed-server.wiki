## Login

Post to `/api/login`

#### Parameters

* `username`
* `password`

#### Returns

```json
{
    "status": INT,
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
                    "link": STR,
                    "pid": INT,
                    "refine": STR
                },
              ]
        },
    ]
}
```


## Register

Post to `/api/register`

Parameters

* username
* passwordhash
* email
* firstname (opt)
* lastname (opt)


