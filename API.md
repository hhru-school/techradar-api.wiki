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


# 8. Radar Versions
## 8.1. Create Radar Version
Creates radar version based on provided parameters.

### Authentication

### URL
`POST /radar-versions`

### Body Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| name  | string  | Desired name of the radar version being created | Required |
| release  | boolean  | Should created radar version be released or not  | Required |
| radarId  | long  | id of the radar to which the radar version will be attached | Required |
| blipEventId  | long  | id of the radar to which the blip will be attached | Optional |

### Example Request
_here might have been TS request_
```json
{
    "name": "version",
    "release": true,
    "radarId": 1,
    "blipEventId": 55
}
```

### Response Parameters
| Parameter  | Type | Description |
| ------------- | ------------- | -------------- |
| id  | long  | id of the created radar version |
| name  | string  | name of the requested radar version |
| release  | boolean  | is this radar version released or not  |
| radarId  | long  | id of the radar to which the radar version attached |
| blipEventId  | long  | id of the blip event to which the radar version is attached |
| creationTime    | timestamp    | moment of radar version creation |
| lastChangeTime    | timestamp    | moment of last radar version changing |

### Example Response
```json
{
    "id": 4,
    "name": "version",
    "release": true,
    "radarId": 1,
    "blipEventId": 55,
    "creationTime": "2023-05-23T14:45:08.954447425Z",
    "lastChangeTime": "2023-05-23T14:45:08.954448677Z"
}
```

### Success status
[201 Created](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201)

## 8.2. Index Radar Versions
Shows all radar versions by radar id.
### Authentication

### URL
`GET /radar-versions`

### Query Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| radar-id  | long  | id of radar to which radar version is attached | Required |

### Body Parameters
No parameters required

### Example Request
_here might have been TS request_


### Response Parameters
| Parameter  | Type | Description |
| ------------- | ------------- | -------------- |
| id  | long  | id of the requested radar version |
| name  | string  | name of the requested radar version |
| release  | boolean  | is this radar version released or not  |
| radarId  | long  | id of the radar to which the radar version attached |
| blipEventId  | long  | id of the blip event to which the radar version is attached |
| creationTime    | timestamp    | moment of radar version creation |
| lastChangeTime    | timestamp    | moment of last radar version changing |

### Example Response
```json
[
    {
        "id": 1,
        "name": "first",
        "release": true,
        "radarId": 1,
        "blipEventId": 50,
        "creationTime": "2023-05-22T10:35:44.263755Z",
        "lastChangeTime": "2023-05-22T10:35:44.263755Z"
    },
    {
        "id": 2,
        "name": "second",
        "release": true,
        "radarId": 1,
        "blipEventId": 76,
        "creationTime": "2023-05-22T10:35:44.263755Z",
        "lastChangeTime": "2023-05-22T10:35:44.263755Z"
    },
    {
        "id": 3,
        "name": "third",
        "release": true,
        "radarId": 1,
        "blipEventId": 77,
        "creationTime": "2023-05-22T10:35:44.263755Z",
        "lastChangeTime": "2023-05-22T10:35:44.263755Z"
    },
    {
        "id": 4,
        "name": "version",
        "release": true,
        "radarId": 1,
        "blipEventId": 55,
        "creationTime": "2023-05-23T14:45:08.954447Z",
        "lastChangeTime": "2023-05-23T14:45:08.954449Z"
    }
]
```

### Success status
[200 OK](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200)

## 8.3. Show Radar Version
Shows specific Radar Version.
### Authentication

### URL
`GET /radar-versions/{radar-version-id}`

### Path Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| radar-version-id  | long  | id of the requested radar version | Required |

### Body Parameters
No parameters required.

### Example Request
_here might have been TS request_

### Response Parameters
| Parameter  | Type | Description |
| ------------- | ------------- | -------------- |
| id  | long  | id of the requested radar version |
| name  | string  | name of the requested radar version |
| release  | boolean  | is this radar version released or not  |
| radarId  | long  | id of the radar to which the radar version attached |
| blipEventId  | long  | id of the blip event to which the radar version is attached |
| creationTime    | timestamp    | moment of radar version creation |
| lastChangeTime    | timestamp    | moment of last radar version changing |

### Example Response
```json
{
    "id": 1,
    "name": "first",
    "release": true,
    "radarId": 1,
    "blipEventId": 50,
    "creationTime": "2023-05-22T10:35:44.263755Z",
    "lastChangeTime": "2023-05-22T10:35:44.263755Z"
}
```

### Success status
[200 OK](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200)

## 8.4. Update Radar Version
Updates specific radar version.
!!updating id and radarId is not supported
### Authentication

### URL
`PUT /radar-versions/{radar-version-id}`

### Path Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| blip-id  | long  | id of the blip to be updated | Required |

### Body Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| id  | long  | id of the radar version _(not updatable)_ |
| name  | string  | Desired name of the radar version | Optional |
| release  | boolean  | Should radar version be released or not  | Optional |
| radarId  | long  | id of the radar to which the radar version is attached _(not updatable)_ | Optional |
| blipEventId  | long  | id of the radar to which the blip will be attached | Optional |

### Example Request
_here might have been TS request_
```json
{
    "id": 4,
    "name": "version",
    "release": true,
    "radarId": 1,
    "blipEventId": 54
}
```

### Response Parameters
| Parameter  | Type | Description |
| ------------- | ------------- | -------------- |
| id  | long  | id of the updated radar version |
| name  | string  | name of the updated radar version |
| release  | boolean  | is this radar version released or not  |
| radarId  | long  | id of the radar to which the radar version attached |
| blipEventId  | long  | id of the blip event to which the radar version is attached |
| creationTime    | timestamp    | moment of radar version creation |
| lastChangeTime    | timestamp    | moment of last radar version changing |

### Example Response
```json
{
    "id": 4,
    "name": "version",
    "release": true,
    "radarId": 1,
    "blipEventId": 54,
    "creationTime": "2023-05-23T14:45:08.954447Z",
    "lastChangeTime": "2023-05-23T14:45:08.954449Z"
}
```

### Success status
[200 OK](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200)

## 8.5. Delete Blip
Deletes specific Radar Version.
### Authentication

### URL
`DELETE /radar-versions/{radar-version-id}`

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

# 9. Container
## 9.1. Create Container
Creates Container based on provided parameters.
Container is just a wrapper for:
* radar entity;
* quadrants of this radar for certain version;
* rings of this radar for certain version;
* blips of this radar for certain version with their current coordinates (quadrant and ring).

### Authentication

### URL
`POST /containers`

### Body Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| radar  | object  | [radar object](https://github.com/hhru-school/techradar-api/wiki/API#31-create-radar) for creation | Required |
| quadrants  | Array of objects  | list of quadrant objects for creation | Required |
| rings  | Array of objects  | list of ring objects for creation | Required |
| blips  | Array of objects  | list of blip objects for creation | Optional |

### Example Request
_here might have been TS request_
```json
{
    "radar": {
        "name": "radarishe",
        "companyId": 1,
        "authorId": 1
    },
    "quadrants": [
        {
            "name": "Data Management",
            "position": 1
        },
        {
            "name": "Frameworks & Tools",
            "position": 2
        },
        {
            "name": "Languages",
            "position": 3
        },
        {
            "name": "Platform & Insfrastructure",
            "position": 4
        }
    ],
    "rings": [
        {
            "name": "adopt",
            "position": 1
        },
        {
            "name": "assess",
            "position": 3
        },
        {
            "name": "hold",
            "position": 4
        },
        {
            "name": "remove",
            "position": 5
        }
    ],
    "blips": [
        {
            "name": "PostgreSQL",
            "description": "",
            "quadrant": {
                "name": "Data Management"
            },
            "ring": {
                "name": "adopt"
            }
        },
        {
            "name": "Cassandra",
            "description": "",
            "quadrant": {
                "name": "Platform & Insfrastructure"
            },
            "ring": {
                "name": "hold"
            }
        }
    ]
}
```

### Response Parameters
| Parameter  | Type | Description |
| ------------- | ------------- | -------------- |
| blipEventId  | long  | id of last created blip events, linked to the radar |
| radar  | object  | created radar |
| quadrants  | array of objects  | created quadrants |
| rings      | array of objects  | created rings |
| blips      | array of objects  | created blips |

### Example Response
```json
{
    "blipEventId": 85,
    "radar": {
        "id": 28,
        "name": "radarishe",
        "authorId": 1,
        "companyId": 1
    },
    "quadrants": [
        {
            "id": 61,
            "name": "Data Management",
            "position": 1,
            "radarId": 28
        },
        {
            "id": 62,
            "name": "Frameworks & Tools",
            "position": 2,
            "radarId": 28
        },
        {
            "id": 63,
            "name": "Languages",
            "position": 3,
            "radarId": 28
        },
        {
            "id": 64,
            "name": "Platform & Insfrastructure",
            "position": 4,
            "radarId": 28
        }
    ],
    "rings": [
        {
            "id": 62,
            "name": "adopt",
            "position": 1,
            "radarId": 28
        },
        {
            "id": 63,
            "name": "assess",
            "position": 3,
            "radarId": 28
        },
        {
            "id": 64,
            "name": "hold",
            "position": 4,
            "radarId": 28
        },
        {
            "id": 65,
            "name": "remove",
            "position": 5,
            "radarId": 28
        }
    ],
    "blips": [
        {
            "id": 80,
            "name": "PostgreSQL",
            "description": "",
            "radarId": 28
        },
        {
            "id": 81,
            "name": "Cassandra",
            "description": "",
            "radarId": 28
        }
    ]
}
```

### Success status
[201 Created](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201)

## 9.2. Show Container
Shows specific Container.
### Authentication

### URL
`GET /containers`

### Query Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| blip-event-id  | long  | id of blip event Container should be based on | Required* |
| radar-version-id  | long  | id of radar version Container should be based on | Required* |
*for now, EXACTLY ONE of those parameters required.
### Body Parameters
No parameters required.

### Example Request
_here might have been TS request_

### Response Parameters
| Parameter  | Type | Description |
| ------------- | ------------- | -------------- |
| blipEventId  | long  | id of the last blip event linked to the radar on given radar version (blip event) |
| radar  | object  | radar to which given radar version (blip event) linked |
| quadrants  | array of objects  | quadrants linked to radar in accordance to given radar version (blip event) |
| rings  | array of objects  | rings linked to radar in accordance to given radar version (blip event) |
| blips  | array of objects  | blips linked to radar in accordance to given radar version (blip event) with coordinates (quadrant and ring) |

### Example Response
```json
{
    "blipEventId": 77,
    "radar": {
        "id": 1,
        "name": "Backend Tech Radar - 2022Q4",
        "authorId": 1,
        "companyId": 1
    },
    "quadrants": [
        {
            "id": 1,
            "name": "Data Management",
            "position": 1,
            "radarId": 1
        },
        {
            "id": 4,
            "name": "Frameworks & Tools",
            "position": 2,
            "radarId": 1
        },
        {
            "id": 2,
            "name": "Languages",
            "position": 3,
            "radarId": 1
        },
        {
            "id": 3,
            "name": "Platform & Insfrastructure",
            "position": 4,
            "radarId": 1
        }
    ],
    "rings": [
        {
            "id": 1,
            "name": "adopt",
            "position": 1,
            "radarId": 1
        },
        {
            "id": 3,
            "name": "assess",
            "position": 3,
            "radarId": 1
        },
        {
            "id": 2,
            "name": "hold",
            "position": 4,
            "radarId": 1
        },
        {
            "id": 4,
            "name": "remove",
            "position": 5,
            "radarId": 1
        }
    ],
    "blips": [
        {
            "id": 1,
            "name": "PostgreSQL!",
            "description": "asdf",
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
        }
    ]
}
```

### Success status
[200 OK](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200)