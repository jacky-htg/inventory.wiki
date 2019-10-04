# Master Suppliers
CRUD master supplier

## Design Table
```
CREATE TABLE suppliers (
	id   BIGINT(20) UNSIGNED NOT NULL AUTO_INCREMENT,
	company_id	INT(10) UNSIGNED NOT NULL,
	code	CHAR(10) NOT NULL UNIQUE,
	name	VARCHAR(255) NOT NULL,
	address VARCHAR(255),
	created TIMESTAMP NOT NULL DEFAULT NOW(),
	updated TIMESTAMP NOT NULL DEFAULT NOW(),
	PRIMARY KEY (id),
	KEY suppliers_company_id (company_id),
	CONSTRAINT fk_suppliers_to_companies FOREIGN KEY (company_id) REFERENCES companies(id)
);
```

## Endpoint
HTTP Method | Url | Description
--- | --- | ---
[GET](#list) | [/suppliers](#list) | Get suppliers list
[POST](#create) | [/suppliers](#create) | Create new supplier
[GET](#view) | [/suppliers/:id](#view) | Get supplier by id
[PUT](#edit) | [/suppliers/:id](#edit) | Edit supplier by id
[DELETE](#delete) | [/suppliers/:id](#delete) | Delete supplier by id

## <a name="list"></a>GET /suppliers

### Request
Name | Type | Validation
--- | --- | ---
code | string | required
name | string | required
address | string |

Example json of payload request :
```
{
	"code": "MHT"
	"name": "Mahaka Hutama Timor"
	"address": "Jl Kukusan Barat no 17 Jakarta Selatan"
}
```
### Response
Code | Text 

### Logic

## <a name="create"></a>POST /suppliers

### Request

### Response

### Logic

## <a name="view"></a>GET /suppliers/:id

### Request

### Response

### Logic

## <a name="edit"></a>PUT /suppliers/:id

### Request

### Response

### Logic

## <a name="delete"></a>DELETE /suppliers/:id

### Request

### Response

### Logic


