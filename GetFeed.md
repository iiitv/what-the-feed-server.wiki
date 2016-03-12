Post to /api/feed/

## getmainfeed

Gets all the feeds subscribed by the user

### Parameters

* `username`
* `feedtype` as `all`

### Returns

```json
"id": INT,
"feeds": [
    {
        "pid": INT,
        "src": STR,
        "type": STR,
        "content": STR,
        "imgurl": STR,
        "url": STR,
        "pubtime": STR
    },
]
```



## getfeed

Gets a feed from the subscription id