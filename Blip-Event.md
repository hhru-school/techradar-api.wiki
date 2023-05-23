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
| comment     | string  | desired comment of the blip event being created | Optional |
| parentId    | long    | id of parent blip event | Required* |
| blipId      | long    | id of the blip to which the blip event will be attached | Required |
| quadrantId  | long    | id of the quadrant to which the blip will be attached since now | Required |
| ringId      | long    | id of the ring to which the blip will be attached since now | Required |
| authorId    | long    | id of the author of the blip event | Required |
* Null available - so, for first node parentId is not required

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

## 7.2. Index Blip Events For Specific Blip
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
| id          | long    | id of requested blip event |
| comment     | string  | comment of the requested blip event |
| parentId    | long    | id of parent blip event |
| blipId      | long    | id of the blip to which the blip event is attached |
| quadrantId  | long    | id of the quadrant to which the blip is attached by this blip event |
| ringId      | long    | id of the ring to which the blip is attached by this blip event |
| authorId    | long    | id of the author of the blip event |
| creationTime    | timestamp    | moment of blip creation |
| lastChangeTime    | timestamp    | moment of last blip changing |
### Example Response
```json
[
    {
        "id": 55,
		"comment": "hello",
        "parentId": 54,
        "blipId": 55,
        "quadrantId": 4,
        "ringId": 1,
        "authorId": 1,
        "creationTime": "2023-05-22T10:35:44.251577Z",
        "lastChangeTime": "2023-05-22T10:35:44.251577Z"
    }
]
```

### Success status
[200 OK](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200)

## 7.3. Index Blip Events For Specific Radar
Shows all blip events by blip event id.
### Authentication

### URL
`GET /blip-events/radar-log`

### Query Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| blip-event-id  | long  | id of blip event, from which search will start  | Required |

### Body Parameters
No parameters required

### Example Request
_here might have been TS request_


### Response Parameters
| Parameter  | Type | Description |
| ------------- | ------------- | -------------- |
| id          | long    | id of requested blip event |
| comment     | string  | comment of the requested blip event |
| parentId    | long    | id of parent blip event |
| blipId      | long    | id of the blip to which the blip event is attached |
| quadrantId  | long    | id of the quadrant to which the blip is attached by this blip event |
| ringId      | long    | id of the ring to which the blip is attached by this blip event |
| authorId    | long    | id of the author of the blip event |
| creationTime    | timestamp    | moment of blip creation |
| lastChangeTime    | timestamp    | moment of last blip changing |
### Example Response
```json
[
    {
        "id": 1,
        "blipId": 1,
        "quadrantId": 1,
        "ringId": 1,
        "authorId": 1,
        "creationTime": "2023-05-22T10:35:44.251577Z",
        "lastChangeTime": "2023-05-22T10:35:44.251577Z"
    },
    {
        "id": 2,
        "parentId": 1,
        "blipId": 2,
        "quadrantId": 1,
        "ringId": 1,
        "authorId": 1,
        "creationTime": "2023-05-22T10:35:44.251577Z",
        "lastChangeTime": "2023-05-22T10:35:44.251577Z"
    },
    {
        "id": 3,
        "parentId": 2,
        "blipId": 3,
        "quadrantId": 1,
        "ringId": 1,
        "authorId": 1,
        "creationTime": "2023-05-22T10:35:44.251577Z",
        "lastChangeTime": "2023-05-22T10:35:44.251577Z"
    }
]
```

### Success status
[200 OK](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200)

## 7.4. Show Blip Event
Shows specific Blip Event.
### Authentication

### URL
`GET /blip-events/{blip-event-id}`

### Path Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| blip-event-id  | long  | id of the requested blip event | Required |

### Body Parameters
No parameters required.

### Example Request
_here might have been TS request_

### Response Parameters
| Parameter  | Type | Description |
| ------------- | ------------- | -------------- |
| id          | long    | id of requested blip event |
| comment     | string  | comment of the requested blip event |
| parentId    | long    | id of parent blip event |
| blipId      | long    | id of the blip to which the blip event is attached |
| quadrantId  | long    | id of the quadrant to which the blip is attached by this blip event |
| ringId      | long    | id of the ring to which the blip is attached by this blip event |
| authorId    | long    | id of the author of the blip event |
| creationTime    | timestamp    | moment of blip creation |
| lastChangeTime    | timestamp    | moment of last blip changing |

### Example Response
```json
{
    "id": 1,
	"comment": "hello world",
    "blipId": 1,
    "quadrantId": 1,
    "ringId": 1,
    "authorId": 1,
    "creationTime": "2023-05-22T10:35:44.251577Z",
    "lastChangeTime": "2023-05-22T10:35:44.251577Z"
}
```

### Success status
[200 OK](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200)

## 7.5. Update Blip Event
Updates specific blip event.
!!updating radarId is not supported
### Authentication

### URL
`PUT /blip-events/{blip-event-id}`

### Path Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| blip-event-id  | long  | id of the blip event to be updated | Required |
### Query Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| move  | boolean  | update and insert or just update flag | Optional |
If move parameter set to true (?move=true), updated blip event will be correctly moved in accordance to it's parentId (all parent's children will become children of updated blip event, all children of blip event will become children of it's previous perent). Otherwise (if move set to false or not presented at all) blip event will just be linked to it's parent blip event (or, if it's a root, to null), other blip events won't be affected.

### Body Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| id  | long  | id of the blip event being updated | Optional |
| comment     | string  | desired comment of the blip event being updated | Optional |
| parentId    | long    | id of parent blip event | Optional |
| blipId      | long    | id of the blip to which the blip event will be attached | Optional |
| quadrantId  | long    | id of the quadrant to which the blip will be attached since now | Optional |
| ringId      | long    | id of the ring to which the blip will be attached since now | Optional |
| authorId    | long    | id of the author of the blip event | Optional |

### Example Request
_here might have been TS request_
```json
{
    "comment": "hello, world",
    "parentId": 76,
    "blipId": 76,
    "quadrantId": 1,
    "ringId": 1,
    "authorId": 1,
    "creationTime": "2023-05-22T10:35:44.251577Z",
    "lastChangeTime": "2023-05-22T10:35:44.251577Z"
}
```

### Response Parameters
| Parameter  | Type | Description |
| ------------- | ------------- | -------------- |
| comment     | string  | desired comment of the updated blip event |
| parentId    | long    | id of parent blip event |
| blipId      | long    | id of the blip to which the blip event is attached |
| quadrantId  | long    | id of the quadrant to which the blip is attached |
| ringId      | long    | id of the ring to which the blip will be attached |
| authorId    | long    | id of the author of the blip event |
| creationTime    | timestamp    | moment of blip creation |
| lastChangeTime    | timestamp    | moment of last blip changing |

### Example Response
```json
{
    "id": 77,
	"comment": "hello, world",
    "parentId": 76,
    "blipId": 76,
    "quadrantId": 1,
    "ringId": 1,
    "authorId": 1,
    "creationTime": "2023-05-22T10:35:44.251577Z",
    "lastChangeTime": "2023-05-23T18:16:14.590146696Z"
}
```

### Success status
[200 OK](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200)

## 7.5. Delete Blip Event
Deletes specific Blip Event.
It can be deleted only when no entity (radar version) has reference to it, otherwise (for now) it's gonna be 500 response.
### Authentication

### URL
`DELETE /blip-events/{blip-event-id}`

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