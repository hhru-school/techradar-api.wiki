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

## 8.5. Delete Radar Version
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