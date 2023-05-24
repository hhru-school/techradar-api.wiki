```json
{
	"info": {
		"_postman_id": "7e55f998-63a2-4278-b9f6-e9e04e315183",
		"name": "techradar",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json",
		"_exporter_id": "24931754"
	},
	"item": [
		{
			"name": "company",
			"item": [
				{
					"name": "Get companies",
					"request": {
						"auth": {
							"type": "bearer",
							"bearer": [
								{
									"key": "token",
									"value": "{{access_token}}",
									"type": "string"
								}
							]
						},
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/companies",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"companies"
							]
						}
					},
					"response": []
				},
				{
					"name": "Get company by id",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/companies/1",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"companies",
								"1"
							]
						}
					},
					"response": []
				},
				{
					"name": "Create companies",
					"request": {
						"auth": {
							"type": "bearer",
							"bearer": [
								{
									"key": "token",
									"value": "{{access_token}}",
									"type": "string"
								}
							]
						},
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"name\": \"hh1\"\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "http://localhost:8080/api/companies",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"companies"
							]
						}
					},
					"response": []
				},
				{
					"name": "Update",
					"request": {
						"method": "PUT",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"name\": \"hh.aud\"\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "http://localhost:8080/api/companies/2",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"companies",
								"2"
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "user",
			"item": [
				{
					"name": "Get users by filter",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/users?companyId=1",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"users"
							],
							"query": [
								{
									"key": "companyId",
									"value": "1"
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "Get user by id",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/users/1",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"users",
								"1"
							]
						}
					},
					"response": []
				},
				{
					"name": "Create user",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"username\": \"test.user\",\r\n    \"password\": \"password\"\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "http://localhost:8080/api/users?companyId=1",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"users"
							],
							"query": [
								{
									"key": "companyId",
									"value": "1"
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "Update user by id",
					"request": {
						"method": "PUT",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"id\": 1,\r\n    \"username\": \"test1.user\"\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "http://localhost:8080/api/users/8",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"users",
								"8"
							],
							"query": [
								{
									"key": "companyId",
									"value": "1",
									"disabled": true
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "Delete user by id",
					"request": {
						"method": "DELETE",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/users/8",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"users",
								"8"
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "radar",
			"item": [
				{
					"name": "Create Radar",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"name\": \"first_test_hh_radar\",\n    \"authorId\": 1,\n    \"companyId\": 1\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "http://localhost:8080/api/radars",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"radars"
							]
						}
					},
					"response": []
				},
				{
					"name": "Index Radars",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/radars?company-id=1",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"radars"
							],
							"query": [
								{
									"key": "company-id",
									"value": "1"
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "Show Radar",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/radars/1",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"radars",
								"1"
							]
						}
					},
					"response": []
				},
				{
					"name": "Update Radar",
					"request": {
						"method": "PUT",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"name\": \"new-radar-name-22\"\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "http://localhost:8080/api/radars/1",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"radars",
								"1"
							]
						}
					},
					"response": []
				},
				{
					"name": "Delete Radar",
					"request": {
						"method": "DELETE",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/radars/3",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"radars",
								"3"
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "quadrant",
			"item": [
				{
					"name": "Update quadrant by id",
					"request": {
						"method": "PUT",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"name\": \"New Quadrant 1\",\r\n    \"position\": 1\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "http://localhost:8080/api/quadrants/1",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"quadrants",
								"1"
							]
						}
					},
					"response": []
				},
				{
					"name": "Create quadrant",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"name\": \"New Quadrant 1\",\r\n    \"position\": 1\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "http://localhost:8080/api/quadrants?radarId=1",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"quadrants"
							],
							"query": [
								{
									"key": "radarId",
									"value": "1"
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "Get quadrant by id",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/quadrants/1",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"quadrants",
								"1"
							]
						}
					},
					"response": []
				},
				{
					"name": "Get quadrants by filter",
					"request": {
						"method": "GET",
						"header": [
							{
								"key": "Authorization",
								"value": "Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2VybmFtZSIsImlhdCI6MTY4Mzc0MTUwMiwiZXhwIjoxNjgzNzQxNjIyfQ.DXlErZhf53wsvESSTih6O8Q4DwcReU7Bjr_Io-h62g8",
								"type": "text"
							}
						],
						"url": {
							"raw": "http://localhost:8080/api/quadrants?radarId=1&actualDate=2025-04-22T13:47:30.569451100Z",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"quadrants"
							],
							"query": [
								{
									"key": "radarId",
									"value": "1"
								},
								{
									"key": "actualDate",
									"value": "2025-04-22T13:47:30.569451100Z"
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "Add quadrant to archive",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/quadrants/archive/1",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"quadrants",
								"archive",
								"1"
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "ring",
			"item": [
				{
					"name": "Update ring by id",
					"request": {
						"method": "PUT",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"name\": \"New Quadrant 1\",\r\n    \"position\": 1\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "http://localhost:8080/api/quadrants/1",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"quadrants",
								"1"
							]
						}
					},
					"response": []
				},
				{
					"name": "Create ring",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"name\": \"New Quadrant 1\",\r\n    \"position\": 1\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "http://localhost:8080/api/rings?radarId=1",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"rings"
							],
							"query": [
								{
									"key": "radarId",
									"value": "1"
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "Get  ring by id",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/quadrants/1",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"quadrants",
								"1"
							]
						}
					},
					"response": []
				},
				{
					"name": "Get rings by filter",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/rings?radarId=1",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"rings"
							],
							"query": [
								{
									"key": "radarId",
									"value": "1"
								},
								{
									"key": "actualDate",
									"value": "2023-04-22T13:47:30.569451100Z",
									"disabled": true
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "Add ring to archive",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/rings/archive/1",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"rings",
								"archive",
								"1"
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "blip",
			"item": [
				{
					"name": "Create Blip",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"name\": \"test1\",\n    \"description\": \"base_description is here\",\n    \"radarId\": 1\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "http://localhost:8080/api/blips",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"blips"
							]
						}
					},
					"response": []
				},
				{
					"name": "Index Blips",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/blips?blip-event-id=77",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"blips"
							],
							"query": [
								{
									"key": "blip-event-id",
									"value": "77"
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "Show Blip",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/blips/1",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"blips",
								"1"
							]
						}
					},
					"response": []
				},
				{
					"name": "Update Blip",
					"request": {
						"method": "PUT",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"name\": \"PostgreSQL!\",\n    \"description\": \"asdf\"\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "http://localhost:8080/api/blips/1",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"blips",
								"1"
							]
						}
					},
					"response": []
				},
				{
					"name": "Delete Blip",
					"request": {
						"method": "DELETE",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/blips/77",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"blips",
								"77"
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "blip-events",
			"item": [
				{
					"name": "Create Blip Event (insert)",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"comment\": \"foo\",\n    \"parentId\": 70,\n    \"blipId\": 76,\n    \"quadrantId\": 3,\n    \"ringId\": 3,\n    \"authorId\": 1\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "http://localhost:8080/api/blip-events?move=true",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"blip-events"
							],
							"query": [
								{
									"key": "move",
									"value": "true"
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "Create Blip Event (no insert)",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"comment\": \"foo\",\n    \"parentId\": 74,\n    \"blipId\": 76,\n    \"quadrantId\": 3,\n    \"ringId\": 3,\n    \"authorId\": 1\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "http://localhost:8080/api/blip-events?insert=false",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"blip-events"
							],
							"query": [
								{
									"key": "insert",
									"value": "false"
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "Index Blip Events",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/blip-events",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"blip-events"
							]
						}
					},
					"response": []
				},
				{
					"name": "Index Blip Events For Specific Blip",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/blip-events?blip-id=55&blip-event-id=77",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"blip-events"
							],
							"query": [
								{
									"key": "blip-id",
									"value": "55"
								},
								{
									"key": "blip-event-id",
									"value": "77"
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "Index Blip Events For Specific Radar",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/blip-events/radar-log?blip-event-id=77",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"blip-events",
								"radar-log"
							],
							"query": [
								{
									"key": "blip-event-id",
									"value": "77"
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "Show Blip Event",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/blip-events/77",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"blip-events",
								"77"
							]
						}
					},
					"response": []
				},
				{
					"name": "Update Blip Event (move)",
					"request": {
						"method": "PUT",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"comment\": \"hello, world\",\n    \"parentId\": 76,\n    \"blipId\": 76,\n    \"quadrantId\": 1,\n    \"ringId\": 2,\n    \"authorId\": 1,\n    \"creationTime\": \"2023-05-22T10:35:44.251577Z\",\n    \"lastChangeTime\": \"2023-05-22T10:35:44.251577Z\"\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "http://localhost:8080/api/blip-events/77?move=true",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"blip-events",
								"77"
							],
							"query": [
								{
									"key": "move",
									"value": "true"
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "Update Blip Event (no move)",
					"request": {
						"method": "PUT",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"comment\": \"hello, world\",\n    \"parentId\": 76,\n    \"blipId\": 76,\n    \"quadrantId\": 1,\n    \"ringId\": 2,\n    \"authorId\": 1,\n    \"creationTime\": \"2023-05-22T10:35:44.251577Z\",\n    \"lastChangeTime\": \"2023-05-22T10:35:44.251577Z\"\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "http://localhost:8080/api/blip-events/77?move=false",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"blip-events",
								"77"
							],
							"query": [
								{
									"key": "move",
									"value": "false"
								}
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "radar-version",
			"item": [
				{
					"name": "Create Radar Version",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"name\": \"version\",\n    \"release\": true,\n    \"radarId\": 1,\n    \"blipEventId\": 55\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "http://localhost:8080/api/radar-versions",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"radar-versions"
							]
						}
					},
					"response": []
				},
				{
					"name": "Index Radar Versions",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/radar-versions?radar-id=1",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"radar-versions"
							],
							"query": [
								{
									"key": "radar-id",
									"value": "1"
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "Show Radar Version",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/radar-versions/4",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"radar-versions",
								"4"
							]
						}
					},
					"response": []
				},
				{
					"name": "Update Radar Version",
					"request": {
						"method": "PUT",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"name\": \"version2\",\n    \"release\": true,\n    \"radarId\": 1,\n    \"blipEventId\": 54\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "http://localhost:8080/api/radar-versions/4",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"radar-versions",
								"4"
							]
						}
					},
					"response": []
				},
				{
					"name": "Delete Radar Version",
					"request": {
						"method": "DELETE",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/radar-versions/4",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"radar-versions",
								"4"
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "container",
			"item": [
				{
					"name": "Create Container",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"radar\": {\n        \"name\": \"radarishe\",\n        \"companyId\": 1,\n        \"authorId\": 1\n    },\n    \"quadrants\": [\n        {\n            \"name\": \"Data Management\",\n            \"position\": 1\n        },\n        {\n            \"name\": \"Frameworks & Tools\",\n            \"position\": 2\n        },\n        {\n            \"name\": \"Languages\",\n            \"position\": 3\n        },\n        {\n            \"name\": \"Platform & Insfrastructure\",\n            \"position\": 4\n        }\n    ],\n    \"rings\": [\n        {\n            \"name\": \"adopt\",\n            \"position\": 1\n        },\n        {\n            \"name\": \"assess\",\n            \"position\": 3\n        },\n        {\n            \"name\": \"hold\",\n            \"position\": 4\n        },\n        {\n            \"name\": \"remove\",\n            \"position\": 5\n        }\n    ],\n    \"blips\": [\n        {\n            \"name\": \"PostgreSQL\",\n            \"description\": \"\",\n            \"quadrant\": {\n                \"name\": \"Data Management\"\n            },\n            \"ring\": {\n                \"name\": \"adopt\"\n            }\n        },\n        {\n            \"name\": \"Cassandra\",\n            \"description\": \"\",\n            \"quadrant\": {\n                \"name\": \"Platform & Insfrastructure\"\n            },\n            \"ring\": {\n                \"name\": \"hold\"\n            }\n        }\n    ]\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "http://localhost:8080/api/containers",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"containers"
							]
						}
					},
					"response": []
				},
				{
					"name": "Show Container (by blip event id)",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/containers?blip-event-id=3",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"containers"
							],
							"query": [
								{
									"key": "blip-event-id",
									"value": "3"
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "Show Container (by radar version id)",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/containers?radar-version-id=3",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"containers"
							],
							"query": [
								{
									"key": "radar-version-id",
									"value": "3"
								}
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "authenticate",
			"item": [
				{
					"name": "Register user",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"username\": \"username@qw.wq\",\r\n    \"password\": \"123\",\r\n    \"confirmPassword\": \"123\"\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "http://localhost:8080/api/auth/register",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"auth",
								"register"
							]
						}
					},
					"response": []
				},
				{
					"name": "Authenticate user",
					"event": [
						{
							"listen": "prerequest",
							"script": {
								"exec": [
									""
								],
								"type": "text/javascript"
							}
						},
						{
							"listen": "test",
							"script": {
								"exec": [
									"pm.environment.set(\"access_token\", JSON.parse(responseBody).access_token);\r",
									"pm.environment.set(\"refresh_token\", JSON.parse(responseBody).refresh_token);\r",
									""
								],
								"type": "text/javascript"
							}
						}
					],
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"username\": \"username@qw.wq\",\r\n    \"password\": \"123\"\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "http://localhost:8080/api/auth/authenticate",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"auth",
								"authenticate"
							]
						}
					},
					"response": []
				},
				{
					"name": "Logout",
					"request": {
						"method": "POST",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/auth/logout",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"auth",
								"logout"
							]
						}
					},
					"response": []
				},
				{
					"name": "Refresh",
					"event": [
						{
							"listen": "test",
							"script": {
								"exec": [
									"pm.environment.set(\"access_token\", JSON.parse(responseBody).access_token);\r",
									"pm.environment.set(\"refresh_token\", JSON.parse(responseBody).refresh_token);\r",
									""
								],
								"type": "text/javascript"
							}
						}
					],
					"request": {
						"auth": {
							"type": "bearer",
							"bearer": [
								{
									"key": "token",
									"value": "{{refresh_token}}",
									"type": "string"
								}
							]
						},
						"method": "POST",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/auth/refresh",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"auth",
								"refresh"
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "test",
			"item": [
				{
					"name": "admin",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/tests/admin",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"tests",
								"admin"
							]
						}
					},
					"response": []
				},
				{
					"name": "user",
					"request": {
						"auth": {
							"type": "bearer",
							"bearer": [
								{
									"key": "token",
									"value": "{{access_token}}",
									"type": "string"
								}
							]
						},
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/tests/user",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"tests",
								"user"
							]
						}
					},
					"response": []
				},
				{
					"name": "admin security",
					"request": {
						"auth": {
							"type": "bearer",
							"bearer": [
								{
									"key": "token",
									"value": "{{access_token}}",
									"type": "string"
								}
							]
						},
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/tests/security/admin",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"tests",
								"security",
								"admin"
							]
						}
					},
					"response": []
				},
				{
					"name": "user security",
					"request": {
						"auth": {
							"type": "bearer",
							"bearer": [
								{
									"key": "token",
									"value": "{{access_token}}",
									"type": "string"
								}
							]
						},
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/tests/security/user",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"tests",
								"security",
								"user"
							]
						}
					},
					"response": []
				},
				{
					"name": "get user",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/api/tests/get/user",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"api",
								"tests",
								"get",
								"user"
							]
						}
					},
					"response": []
				}
			]
		}
	],
	"auth": {
		"type": "bearer",
		"bearer": [
			{
				"key": "token",
				"value": "{{access_token}}",
				"type": "string"
			}
		]
	},
	"event": [
		{
			"listen": "prerequest",
			"script": {
				"type": "text/javascript",
				"exec": [
					""
				]
			}
		},
		{
			"listen": "test",
			"script": {
				"type": "text/javascript",
				"exec": [
					""
				]
			}
		}
	]
}
```