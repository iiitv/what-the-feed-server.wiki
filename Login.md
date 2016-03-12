## Login

Post to `/api/login`

#### Parameters

* username or email
* passwordhash

#### Returns

```json
{
"username": STR,
"id": INT,
"feeds": [
 {
  "name": STR,
  "services": [
   {
    "link": STR,
    "pid": INT,
    "service": STR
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


