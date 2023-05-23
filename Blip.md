# 6. Blips
## 6.1. Create Blip
Creates blip based on provided parameters.

### Authentication

### URL
`POST /blips`

### Body Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| name  | string  | Desired name of the blip being created | Required |
| description  | string  | Desired description of the blip being created | Required |
| radarId  | long  | id of the radar to which the blip will be attached | Required |

### Example Request
_here might have been TS request_
```json
{
    "name": "test1",
    "description": "base_description is here",
    "radarId": 1
}
```

### Response Parameters
| Parameter  | Type | Description |
| ------------- | ------------- | -------------- |
| id  | long  | id of the created blip |
| name  | string  | Name of the created blip |
| description  | string  | Description of the created blip |
| radarId  | long  | id of the radar the blip is attached to |

### Example Response
```json
{
    "id": 77,
    "name": "test1",
    "description": "base_description is here",
    "radarId": 1
}
```

### Success status
[201 Created](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201)

## 6.2. Index Blips
Shows all blips by blip event id.
### Authentication

### URL
`GET /blips`

### Query Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| blip-event-id  | long  | id of blip event, which is bind to a certain radar | Required |

### Body Parameters
No parameters required

### Example Request
_here might have been TS request_


### Response Parameters
| Parameter  | Type | Description |
| ------------- | ------------- | -------------- |
| id  | long  | id of the requested blip |
| name  | string  | name of the requested blip |
| description  | string  | description of the requested blip |
| quadrantId  | long  | quadrant id where requested blip is placed |
| ringId  | long  | ring id where requested blip is placed |
| radarId  | long  | id of the radar requested blip is attached to |

### Example Response
```json
[
    {
        "id": 1,
        "name": "PostgreSQL",
        "description": "",
        "quadrantId": 1,
        "ringId": 1,
        "radarId": 1
    },
    {
        "id": 2,
        "name": "Cassandra",
        "description": "",
        "quadrantId": 1,
        "ringId": 1,
        "radarId": 1
    },
    {
        "id": 3,
        "name": "Redis",
        "description": "",
        "quadrantId": 1,
        "ringId": 1,
        "radarId": 1
    },
    {
        "id": 4,
        "name": "Memcached",
        "description": "",
        "quadrantId": 1,
        "ringId": 2,
        "radarId": 1
    }
]
```

### Success status
[200 OK](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200)

## 6.3. Show Blip
Shows specific Blip.
### Authentication

### URL
`GET /blips/{blip-id}`

### Path Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| blip-id  | long  | id of the requested blip | Required |

### Body Parameters
No parameters required.

### Example Request
_here might have been TS request_

### Response Parameters
| Parameter  | Type | Description |
| ------------- | ------------- | -------------- |
| id  | long  | id of the requested blip |
| name  | string  | name of the requested blip |
| description  | string  | description of the requested blip |
| radarId  | long  | id of the radar requested blip is attached to  |

### Example Response
```json
{
    "id": 1,
    "name": "PostgreSQL",
    "description": "",
    "radarId": 1
}
```

### Success status
[200 OK](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200)

## 6.4. Update Blip
Updates specific blip.
!!updating radarId is not supported
### Authentication

### URL
`PUT /blips/{blip-id}`

### Path Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| blip-id  | long  | id of the blip to be updated | Required |

### Body Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| id  | long  | id of the blip being updated | Optional |
| name  | string  | Desired name of the blip being updated | Optional |
| description  | string  | Desired description of the blip being updated | Optional |
| radarId  | long  | id of the radar updated blip is attached to _(not updatable)_ | Optional |

### Example Request
_here might have been TS request_
```json
{
    "name": "PostgreSQL!",
    "description": "asdf"
}
```

### Response Parameters
| Parameter  | Type | Description |
| ------------- | ------------- | -------------- |
| id  | long  | id of the updated blip |
| name  | string  | name of the updated blip |
| description  | string  | description of the updated blip |
| radarId  | long  | id of the radar updated blip is attached to _(not updatable)_ |

### Example Response
```json
{
    "id": 1,
    "name": "PostgreSQL!",
    "description": "asdf",
    "radarId": 1
}
```

### Success status
[200 OK](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200)

## 6.5. Delete Blip
Deletes specific Blip.
It can be deleted only when no entity (blip event) has reference to it, otherwise (for now) it's gonna be 500 response.
### Authentication

### URL
`DELETE /blips/{blip-id}`

### Request Parameters
No parameters required.

### Example Request
_here might have been TS request_

### Response Parameters
None.

### Example Response
No response.

### Success status
[204 No Content](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/204)