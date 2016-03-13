Post to /api/feed/

## addsubscription

* Adds a new sub 
* requires auth


## changesubscription

* requires authentication
* pass all subscription links as input, that is replaced


## deletesubscription

* deletes a subscription
* requires authentication


#### NOTES

* requires authentication means you have to send both userid (id) and password (password) in the POST request.
```
{
  'id': INT,
  'password': STR
}
```