# 3. Radar
## 3.1. Create Radar
Creates radar based on provided parameters.

### Authentication

### URL
`POST /radars`

### Body Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| name  | string  | Desired name of the radar being created | Required |
| authorId  | long  | ID of the user creating radar | Required |
| companyId  | long  | id of the company that will own the Radar  | Required |

### Example Request
_here might have been TS request_
```json
{
    "name": "first_test_hh_radar",
    "authorId": 1,
    "companyId": 1
}
```

### Response Parameters
| Parameter  | Type | Description |
| ------------- | ------------- | -------------- |
| id  | long  | id of the created radar |
| name  | string  | Name of the created radar |
| authorId  | long  | User id of the created radar |
| companyId  | long  | Company id of the created radar  |

### Example Response
```json
{
    "id": 6,
    "name": "first_test_hh_radar",
    "authorId": 1,
    "companyId": 1
}
```

### Success status
[201 Created](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201)

## 3.2. Index Radars
Shows all radars belongs to a certain company.
### Authentication

### URL
`GET /radars`

### Query Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| company-id  | long  | id of the company - the owner of the radar | Required |

### Body Parameters
No parameters required

### Example Request
_here might have been TS request_


### Response Parameters
| Parameter  | Type | Description |
| ------------- | ------------- | -------------- |
| id  | long  | id of the requested radar |
| name  | string  | Name of the requested radar |

### Example Response
```json
[
    {
        "id": 1,
        "name": "Backend Tech Radar - 2022Q4"
    },
    {
        "id": 2,
        "name": "first_test_radar"
    },
    {
        "id": 4,
        "name": "first_test_radar_2"
    },
    {
        "id": 6,
        "name": "first_test_radar1212"
    }
]
```

### Success status
[200 OK](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200)

## 3.3. Show Radar
Shows specific radar.
### Authentication

### URL
`GET /radars/{radar-id}`

### Path Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| radar-id  | long  | id of the requested radar | Required |

### Body Parameters
No parameters required.

### Example Request
_here might have been TS request_

### Response Parameters
| Parameter  | Type | Description |
| ------------- | ------------- | -------------- |
| id  | long  | id of the requested radar |
| name  | string  | Name of the requested radar |
| authorId  | long  | id of the user - the owner of the radar |
| companyId  | long  | id of the company - the owner of the radar |

### Example Response
```json
{
    "id": 1,
    "name": "Backend Tech Radar - 2022Q4",
    "authorId": 1,
    "companyId": 1
}
```

### Success status
[200 OK](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200)

## 3.4. Update Radar
Updates specific radar.
!! updating of author (user) and company not supported.
### Authentication

### URL
`PUT /radars/{radar-id}`

### Path Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| radar-id  | long  | id of the radar to be updated | Required |

### Body Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| id  | long  | id of the radar being updated | Optional |
| name  | string  | Desired name of the radar being updated | Optional |
| authorId  | long  | id of the user - the owner of the updated radar _(not updatable)_ | Optional |
| companyId  | long  | id of the company - the owner of the updated radar _(not updatable)_ | Optional |

### Example Request
_here might have been TS request_
```json
{
    "id": 1,
    "name": "new-radar-name-2"
}
```

### Response Parameters
| Parameter  | Type | Description |
| ------------- | ------------- | -------------- |
| id  | long  | id of the updated radar |
| name  | string  | Name of the updated radar |
| authorId  | long  | id of the user - the owner of the updated radar |
| companyId  | long  | id of the company - the owner of the updated radar |

### Example Response
```json
{
    "id": 1,
    "name": "new-radar-name-2",
    "authorId": 1,
    "companyId": 1
}
```

### Success status
[200 OK](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200)

## 3.5. Delete Radar
Deletes specific radar.
It can be deleted only when no entity has reference to it, otherwise (for now) it's gonna be 500 response.
### Authentication

### URL
`DELETE /radars/{radar-id}`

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