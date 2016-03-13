Post to /api/feed/

## /getmainfeed

Gets all the feeds subscribed by the user

### Parameters

* `id`

### Returns

```json
"id": INT,
"feeds": [
    {
        "pid": INT,
        "subsid": INT,
        "network": STR,
        "content": STR,
        "imgurl": STR,
        "url": STR,
        "time": STR,
        "name": STR
    },
]
```



## /getfeed

Gets a feed from the subscription id (subsid)