# Master Companies
Master of Companies. To manage company registration and verification, company setting, read and update data of companies. 

## Feautures
- [ ] Company registration
- [ ] Company Verification
- [ ] Company setting
- [x] View and update data of companies

## Design of Database
- Table of company registration [to be discuss]
- Table of company setting  [to be discuss]
- table of companies
```
CREATE TABLE companies (
	id   INT(10) UNSIGNED NOT NULL AUTO_INCREMENT,
	code	char(10) NOT NULL UNIQUE,
	name	varchar(255) NOT NULL,
	address	varchar(255),
	created TIMESTAMP NOT NULL DEFAULT NOW(),
	updated TIMESTAMP NOT NULL DEFAULT NOW(),
	PRIMARY KEY (id)
);
``` 

## Endpoints
HTTP Method | Url | Description
--- | --- | ---
POST | /companies/registrations | Registration of company and main user
PUT | /companies/verifications | Verification of company
PUT | /companies/settings | Setting of companies. ex: select whole of feature or cherry pick some of feature
[GET](#view) | [/companies/:id](#view) | Get company by id
[PUT](#update) | [/companies/:id](#update) | Update company data by id

## POST /companies/registrations
[to be discuss]

## PUT /companies/verifications
 [to be discuss]

## PUT /companies/settings
 [to be discuss]

## <a name="view"></a>GET /companies/:id
### Headers
Key | Value | Description
--- | --- | ---
Token | string | Get token value from /login
 
### Response Payloads
HTTP Code | Status | Description
--- | --- | ---
400 | Bad Request | There is not token parameter in header 
404 | Not Found | Company not found in database  
401 | Forbidden | You don't have permission
500 | Internal Server Error | some un-handle error in server 
200 | OK | OK
```
{
    "status_code": "REBEL-400",
    "status_message": "Bad Request",
    "data": null
}
```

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

### Headers
Key | Value | Description
--- | --- | ---
Token | string | Get token value from /login

### Request Payloads
```
{
	"id": 1,
	"address": "alamatku"
}
```
### Response Payloads
HTTP Code | Status | Description
--- | --- | ---
400 | Bad Request | There is not token parameter in header / id is required 
404 | Not Found | Company not found in database  
401 | Forbidden | You don't have permission
500 | Internal Server Error | some un-handle error in server 
200 | OK | OK

```
{
    "status_code": "REBEL-400",
    "status_message": "Bad Request",
    "data": null
}
```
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