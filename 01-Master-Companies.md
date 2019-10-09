# Master Companies

## GET /companies/:id
### Response Payloads
```
{
    "status_code": "REBEL-200",
    "status_message": "OK",
    "data": {
        "id": 1,
        "code": "DM",
        "name": "Dummy",
        "address": ""
    }
}
```

## PUT /companies/:id
### Request Payloads
```
{
	"id": 1,
	"address": "alamatku"
}
```
### Response Payloads
```
{
    "status_code": "REBEL-200",
    "status_message": "OK",
    "data": {
        "id": 1,
        "code": "DM",
        "name": "Dummy",
        "address": "alamatku"
    }
}
```
