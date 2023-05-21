# Company
## Create Company
Creates company based on provided parameters.

### Authentication

### URL
`POST /companies`

### Request Parameters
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

## Index Companies
Shows all companies.
### Authentication

### URL
`GET /companies`

### Request Parameters
No parameters required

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

## Show Company
Shows specific company.
### Authentication

### URL
`GET /companies/{company-id}`

### Request Parameters
No parameters required.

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

## Update Company
Updates specific company.

### Authentication

### URL
`PUT /companies/{company-id}`

### Request Parameters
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
## Delete Company

# User
## Create
## Read
## Update
## Delete

# Radar
## Create
## Read
## Update
## Delete

# Quadrants
## Create
## Read
## Update
## Delete

# Rings
## Create
## Read
## Update
## Delete

# Blips
## Create
## Read
## Update
## Delete

# Blip events
## Create
## Read
## Update
## Delete

# Radar versions
## Create
## Read
## Update
## Delete

# Container
## Create
## Read
## Update
## Delete