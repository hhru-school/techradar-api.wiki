# Create
### URL
`POST /api/blip-templates`
### Body parameters
| Parameter  | Type | Description | Requirement Type | Constraints |
| ------------- | ------------- | -------------- | ------------ | ------------ |
| Name  | String  | Part of template\`s name you`ll see | Required | (length <= 45) and (starts/ends NOT with a space) |
| Descripription  | String  | Part of template\`s name you`ll see | Required | length <= 500 | 
### Request
```json
{
    "name": "example",
    "description": "example description"
}
```

### Response
_Status 200_:
```json
{
    "name": "example",
    "description": "example description"
}
```

_Status 400_:
```json
{
    "message": "не должно равняться null; Description must be not null;",
    "status": "BAD_REQUEST",
    "timestamp": "2023-06-14T15:03:28.565249093Z",
    "type": "CONSTRAINT_VIOLATION"
}
```

# Update
### URL
`PUT /api/blip-templates/{name}`
### Body parameters
| Parameter  | Type | Description | Requirement Type | Constraints |
| ------------- | ------------- | -------------- | ------------ | ------------ |
| Descripription  | String  | Part of template\`s name you`ll see | Required | length <= 500 | 

### Request
```json
{
    "description": "example description"
}
```
### Response
_Status 200_:
```json
{
    "description": "example description"
}
```
_Status 404_:
```json
{
    "message": "BlipTemplate not found by property = example",
    "status": "NOT_FOUND",
    "timestamp": "2023-06-15T15:10:08.803628159Z",
    "type": "NOT_FOUND"
}
```

# Get by exact name
### URL
`GET /api/blip-templates/{name}`
### Path parameters
| Parameter  | Type | Description | Requirement Type | Constraints |
| ------------- | ------------- | -------------- | ------------ | ------------ |
| name  | string  | template\`s name you`ll see | Required | - |

### Response
_Status 200_:
```json
{
    "name": "example",
    "description": "example description"
}
```
_Status 404_:
```json
{
    "message": "BlipTemplate not found by property = example",
    "status": "NOT_FOUND",
    "timestamp": "2023-06-15T15:19:08.541702187Z",
    "type": "NOT_FOUND"
}
```

# Search
### URL
`GET /api/blip-templates/search/q={name-part}`
### Query parameters
| Parameter  | Type | Description | Requirement Type | Constraints |
| ------------- | ------------- | -------------- | ------------ | ------------ |
| name-part  | string  | part of template\`s name you`ll see | Required | - |

### Body Parameters
No parameters required.

### Response
_Status 200_:
```json
[
    {
        "name": "Java 17",
        "description": "The best choise ever"
    },
    {
        "name": "JavaScript ECMAScript 2022",
        "description": "Programming language"
    }
]
```
# Delete
### URL
`DELETE /api/blip-templates/{name}`
### Path parameters
| Parameter  | Type | Description | Requirement Type | Constraints |
| ------------- | ------------- | -------------- | ------------ | ------------ |
| name  | string  | template`s name | Required | - |

### Response
_Status 204_