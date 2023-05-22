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

# 2. User
## Create
## Read
## Update
## Delete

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


# 4. Quadrants
## Create
## Read
## Update
## Delete

# 5. Rings
## Create
## Read
## Update
## Delete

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

# 7. Blip Events
## 7.1. Create Blip Event
Creates blip event based on provided parameters.

### Authentication

### URL
`POST /blip-events`

### Query Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| insert  | boolean  | create and insert or just create flag | Optional |
If insert parameter set to true (?insert=true), created blip event will be correctly inserted in 'radar-log' in accordance to it's parentId (all parent's children will become children of newly created blip event). Otherwise (if insert set to false or not presented at all) blip event will just be linked to it's parent blip event (or, if it's a root, to null), other blip events won't be affected.

### Body Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| comment     | string  | desired comment of the blip event being created | Required |
| parentId    | long    | id of parent blip event | Required |
| blipId      | long    | id of the blip to which the blip event will be attached | Required |
| quadrantId  | long    | id of the quadrant to which the blip will be attached since now | Required |
| ringId      | long    | id of the ring to which the blip will be attached since now | Required |
| authorId    | long    | id of the author of the blip event | Required |


### Example Request
_here might have been TS request_
```json
{
    "comment": "foo",
    "parentId": 77,
    "blipId": 76,
    "quadrantId": 3,
    "ringId": 3,
    "authorId": 1
}
```

### Response Parameters
| Parameter  | Type | Description |
| ------------- | ------------- | -------------- |
| comment     | string  | desired comment of the blip event being created |
| parentId    | long    | id of parent blip event |
| blipId      | long    | id of the blip to which the blip event will be attached |
| quadrantId  | long    | id of the quadrant to which the blip will be attached since now |
| ringId      | long    | id of the ring to which the blip will be attached since now |
| authorId    | long    | id of the author of the blip event |
| creationTime    | timestamp    | moment of blip creation |
| lastChangeTime    | timestamp    | moment of last blip changing |

### Example Response
```json
{
    "id": 80,
    "comment": "foo",
    "parentId": 77,
    "blipId": 76,
    "quadrantId": 3,
    "ringId": 3,
    "authorId": 1,
    "creationTime": "2023-05-22T13:42:11.138524884Z",
    "lastChangeTime": "2023-05-22T13:42:11.138525455Z"
}
```

### Success status
[201 Created](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201)

## 7.2. Index Blip Events
Shows all blip events by blip id and blip event id.
### Authentication

### URL
`GET /blip-events`

### Query Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| blip-event-id  | long  | id of blip event, from which search will start  | Optional* |
| blip-id        | long  | id of blip, for which client wants to get  | Optional* |
\* Both of those parameters should be at the same time provided or not provided. They works in pair.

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

## 7.3. Show Blip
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

## 7.4. Update Blip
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

## 7.5. Delete Blip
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


# Radar Versions
## Create
## Read
## Update
## Delete

# Container
## Create
## Read
## Update
## Delete