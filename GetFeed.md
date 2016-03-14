Post to /api/feed/

## /getmainfeed

Gets all the feeds subscribed by the user

### Parameters

* `id` - The user id

### Returns

```json
"code": INT,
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

### Parameters

* `subsid` - The subscription ID

### Returns

* Same as `getmainfeed`