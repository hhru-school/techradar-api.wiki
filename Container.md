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