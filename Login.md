## Login

Post to `/api/login`

#### Parameters

* username or email
* passwordhash

#### Returns

```json
"username": STR,
"id": INT,
"firstname": STR,
"lastname": STR,
"email": STR,
"subscriptions": [
 {
  "name": STR,
  "links": [
   {
    "link": STR,
    "pid": INT,
    "service": STR,
    "name": STR
   },
  ]
 },
]
```


## Register

Post to `/api/register`

Parameters

* username
* passwordhash
* email
* firstname (opt)
* lastname (opt)


