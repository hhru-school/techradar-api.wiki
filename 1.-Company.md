# 1. Company
## 1.1. Create Company
Creates company based on provided parameters.

### Authentication

### URL
`POST /companies`

### Body Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| name  | string  | Desired name of the company being created | Required |

### Example Request
_here might have been TS request_
```json
{
    "name": "HeadHunter"
}
```

### Response Parameters
| Parameter  | Type | Description |
| ------------- | ------------- | -------------- |
| id  | long  | id of the created company |
| name  | string  | Name of the created company |

### Example Response
```json
{
    "id": 2,
    "name": "HeadHunter"
}
```

### Success status
[201 Created](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201)

## 1.2. Index Companies
Shows all companies.
### Authentication

### URL
`GET /companies`

### Example Request
_here might have been TS request_

### Response Parameters
| Parameter  | Type | Description |
| ------------- | ------------- | -------------- |
| id  | long  | id of the requested company |
| name  | string  | Name of the requested company |

### Example Response
```json
[
    {
        "id": 1,
        "name": "HeadHunter"
    },
    {
        "id": 2,
        "name": "HeadHunter2"
    }
]
```

### Success status
[200 OK](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200)

## 1.3. Show Company
Shows specific company.
### Authentication

### URL
`GET /companies/{company-id}`

### Path Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | --------------- |
| id  | long  | id of the company | Required |

### Example Request
_here might have been TS request_

### Response Parameters
| Parameter  | Type | Description |
| ------------- | ------------- | -------------- |
| id  | long  | id of the requested company |
| name  | string  | Name of the requested company |

### Example Response
```json
{
    "id": 1,
    "name": "HeadHunter"
}
```

### Success status
[200 OK](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200)

## 1.4. Update Company
Updates specific company.

### Authentication

### URL
`PUT /companies/{company-id}`

### Path Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| company-id  | long  | id of the company to be updated | Required |

### Body Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| id  | long  | id of the company being updated | Optional |
| name  | string  | Desired name of the company being updated | Optional |

### Example Request
_here might have been TS request_
```json
{
    "name": "HeadHunter42"
}
```

### Response Parameters
| Parameter  | Type | Description |
| ------------- | ------------- | -------------- |
| id  | long  | id of the updated company |
| name  | string  | Name of the updated company |

### Example Response
```json
{
    "id": 2,
    "name": "HeadHunter42"
}
```

### Success status
[200 OK](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200)

## 1.5. Delete Company
Deletes specific company.
It can be deleted only when no entity has reference to it, otherwise (for now) it's gonna be 500 response.
### Authentication

### URL
`DELETE /companies/{company-id}`

### Path Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| company-id  | long  | id of the company to be deleted | Required |

### Body Parameters
No parameters required.

### Example Request
_here might have been TS request_

### Response Parameters
None.

### Example Response
No response.

### Success status
[204 No Content](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/204)