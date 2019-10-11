# Master Companies
Master of Companies

## Endpoints
HTTP Method | Url | Description
--- | --- | ---
[GET](#view) | [/companies/:id](#view) | Get company by id
[PUT](#update) | [/companies/:id](#update) | Update company data by id

## <a name="view"></a>GET /companies/:id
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
### Logic 
You need grant permission for access this end point. You can only view the company data in accordance with your profile. If you are a user of a company "ABC", then You can only view data of company "ABC". 

## <a name="update"><a>PUT /companies/:id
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

### Logic
You need grant permission for access this end point. You can only update the company data in accordance with your profile. If you are a user of a company "ABC", then You can only update data of company "ABC".