`{
	"info": {
		"_postman_id": "6f79e04d-6246-4146-8df6-e7e94d5db8d4",
		"name": "Quinzaine",
		"description": "# Introduction\nRecupère toutes les données de la BDD pour l'utilisation de notre application principalement en CRUD d'utilisateur, de bières, brasseries, types et event.\n\n# Overview\nThings that the developers should know about\n\n# Authentication\nUtilise l'utilisation de token pour certaine route\n\n# Error Codes\nErreur 405 quand la demande ne peut pas se faire, Erreur 404 lors d'une absence de donnée, et erreur 500 si un crash plus important se fait .\n\n# Rate limit\nAucune, mais en générale les requêtes se font 1 par 1",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json",
		"_exporter_id": "14989519"
	},
	"item": [
		{
			"name": "Beer",
			"item": [
				{
					"name": "GET ALL BEER",
					"event": [
						{
							"listen": "test",
							"script": {
								"exec": [
									" pm.test(\"Success = 1 \", function () {\r",
									"        var jsonData = pm.response.json();\r",
									"        pm.expect(jsonData.success).to.eql(1);\r",
									"    });\r",
									" pm.test(\"Status code is 200\", function () {\r",
									"        pm.response.to.have.status(200);\r",
									"    });\r",
									"\r",
									"//On regarde si on reçoit bien toutes les données\r",
									"pm.test(\"Body matches string\", function () {\r",
									"    pm.expect(pm.response.text()).to.include(\"data\" && \"Dark Sister\");\r",
									"});\r",
									""
								],
								"type": "text/javascript"
							}
						}
					],
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "localhost:3000/api/beers/",
							"host": [
								"localhost"
							],
							"port": "3000",
							"path": [
								"api",
								"beers",
								""
							]
						}
					},
					"response": []
				},
				{
					"name": "GET BEER BY NOT EXISTING",
					"event": [
						{
							"listen": "test",
							"script": {
								"exec": [
									"pm.test(\"Status code is 404\", function () {\r",
									"    pm.response.to.have.status(404);\r",
									"});"
								],
								"type": "text/javascript"
							}
						}
					],
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "localhost:3000/api/beers/id/2",
							"host": [
								"localhost"
							],
							"port": "3000",
							"path": [
								"api",
								"beers",
								"id",
								"2"
							]
						}
					},
					"response": []
				},
				{
					"name": "GET BEER BY ID OK",
					"event": [
						{
							"listen": "test",
							"script": {
								"exec": [
									"pm.test(\"Status code is 200\", function () {\r",
									"    pm.response.to.have.status(200);\r",
									"});\r",
									"pm.test(\"Regarde si data conatins Beer id : 5 => Blanche Neuve\", function () {\r",
									"    var test = pm.environment.get(\"data\");\r",
									"    var jsonData = pm.response.json();\r",
									"    pm.expect(jsonData.data).to.eql(test);\r",
									"\r",
									"});"
								],
								"type": "text/javascript"
							}
						},
						{
							"listen": "prerequest",
							"script": {
								"exec": [
									"pm.environment.set(\"data\", {\r",
									"        \"idBrewery\": 3,\r",
									"        \"idType\": 6,\r",
									"        \"beerName\": \"Blanche-Neuve\",\r",
									"        \"degree\": 3.5,\r",
									"        \"isNew\": 0,\r",
									"        \"price\": 3,\r",
									"        \"imageUrl\": \"../data/images/Bush-Blonde-33cl.webp\",\r",
									"        \"quantite\": 25\r",
									"    });"
								],
								"type": "text/javascript"
							}
						}
					],
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "localhost:3000/api/beers/id/5",
							"host": [
								"localhost"
							],
							"port": "3000",
							"path": [
								"api",
								"beers",
								"id",
								"5"
							]
						}
					},
					"response": []
				},
				{
					"name": "ADD NEW BEER",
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
									"\r",
									"\r",
									"pm.test(\"Successful POST request\", function () {\r",
									"    pm.expect(pm.response.code).to.be.oneOf([201, 202]);\r",
									"});"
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
							"raw": "{\r\n   \"degree\" : 9,\r\n    \"idBrewery\": 1,\r\n    \"price\":2, \r\n    \"beerName\": \"Regalade\",\r\n    \"idType\":1,\r\n    \"quantite\":25,\r\n    \"stock\":1,\r\n    \"isNew\":0\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "localhost:3000/api/beers/",
							"host": [
								"localhost"
							],
							"port": "3000",
							"path": [
								"api",
								"beers",
								""
							]
						}
					},
					"response": []
				},
				{
					"name": "GET BEER IF CONTAIN OK",
					"event": [
						{
							"listen": "prerequest",
							"script": {
								"exec": [
									"pm.environment.set(\"blanche\", [{\r",
									"            \"idBrewery\": 3,\r",
									"            \"idType\": 6,\r",
									"            \"beerName\": \"Blanche-Neuve\",\r",
									"            \"degree\": 3.5,\r",
									"            \"isNew\": 0,\r",
									"            \"price\": 3,\r",
									"            \"quantite\": 25,\r",
									"            \"imageUrl\": \"../data/images/Bush-Blonde-33cl.webp\"\r",
									"        }]);"
								],
								"type": "text/javascript"
							}
						},
						{
							"listen": "test",
							"script": {
								"exec": [
									"pm.test(\"Status code is 200\", function () {\r",
									"    pm.response.to.have.status(200);\r",
									"});\r",
									"pm.test(\"Get Blanche Neuve\", function () {\r",
									"\r",
									"    test = pm.environment.get(\"blanche\");\r",
									"    var jsonData = pm.response.json();\r",
									"    pm.expect(jsonData.data).to.eql(test);\r",
									"});"
								],
								"type": "text/javascript"
							}
						}
					],
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "localhost:3000/api/beers/Blanche",
							"host": [
								"localhost"
							],
							"port": "3000",
							"path": [
								"api",
								"beers",
								"Blanche"
							]
						}
					},
					"response": []
				},
				{
					"name": "GET BEER IF CONTAIN NOT EXISTING",
					"event": [
						{
							"listen": "prerequest",
							"script": {
								"exec": [
									"pm.environment.set(\"vide\", []);"
								],
								"type": "text/javascript"
							}
						},
						{
							"listen": "test",
							"script": {
								"exec": [
									"pm.test(\"Status code is 200\", function () {\r",
									"    pm.response.to.have.status(200);\r",
									"});\r",
									"pm.test(\"Get Array Vide\", function () {\r",
									"\r",
									"    test = pm.environment.get(\"vide\");\r",
									"    var jsonData = pm.response.json();\r",
									"    pm.expect(jsonData.data).to.eql(test);\r",
									"});"
								],
								"type": "text/javascript"
							}
						}
					],
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "localhost:3000/api/beers/Blancheaaaa",
							"host": [
								"localhost"
							],
							"port": "3000",
							"path": [
								"api",
								"beers",
								"Blancheaaaa"
							]
						},
						"description": "Test si la requete renvoi bien un tableau vide représentant ici une recherche d'une bière qui n'existerais pas ."
					},
					"response": []
				},
				{
					"name": "DELETE BEER BY ID OK",
					"event": [
						{
							"listen": "test",
							"script": {
								"exec": [
									"pm.test(\"Status code is 200\", function () {\r",
									"    pm.response.to.have.status(200);\r",
									"});\r",
									""
								],
								"type": "text/javascript"
							}
						}
					],
					"request": {
						"method": "DELETE",
						"header": [],
						"url": {
							"raw": "localhost:3000/api/beers/id/15",
							"host": [
								"localhost"
							],
							"port": "3000",
							"path": [
								"api",
								"beers",
								"id",
								"15"
							]
						},
						"description": "Supprime une biere si elle existe, en l'occurence ne marche qu'une fois, du coup il faut changer l'id pour que ça marche"
					},
					"response": []
				},
				{
					"name": "DELETE BEER BY ID NOT OK",
					"event": [
						{
							"listen": "test",
							"script": {
								"exec": [
									"pm.test(\"Status code is 404\", function () {\r",
									"    pm.response.to.have.status(404);\r",
									"});"
								],
								"type": "text/javascript"
							}
						}
					],
					"request": {
						"method": "DELETE",
						"header": [],
						"url": {
							"raw": "localhost:3000/api/beers/id/17122",
							"host": [
								"localhost"
							],
							"port": "3000",
							"path": [
								"api",
								"beers",
								"id",
								"17122"
							]
						},
						"description": "Supprime une biere si elle existe, en l'occurence ne marche qu'une fois, du coup il faut changer l'id pour que ça marche"
					},
					"response": []
				},
				{
					"name": "UPDATE BEER BY ID",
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
									"pm.test(\"Status code is 200\", function () {\r",
									"    pm.response.to.have.status(200);\r",
									"});\r",
									""
								],
								"type": "text/javascript"
							}
						}
					],
					"request": {
						"method": "PATCH",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"beerName\" : \"REGALADE\",\r\n    \"degree\": 8,\r\n    \"price\" : 55\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "localhost:3000/api/beers/id/7",
							"host": [
								"localhost"
							],
							"port": "3000",
							"path": [
								"api",
								"beers",
								"id",
								"7"
							]
						}
					},
					"response": []
				}
			],
			"description": "Tous les test et requêtes pour les **bières** stokées dans la bdd"
		},
		{
			"name": "User",
			"item": [
				{
					"name": "getUsers",
					"event": [
						{
							"listen": "test",
							"script": {
								"exec": [
									"pm.test(\"Status code is 200\", function () {\r",
									"    pm.response.to.have.status(200);\r",
									"});\r",
									"pm.test(\"Body matches string lullu,henri,lulua\", function () {\r",
									"    pm.expect(pm.response.text()).to.include(\"lullu\",\"henri\",\"lulua\");\r",
									"});\r",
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
									"value": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJyZXN1bHQiOnsicHNldWRvIjoibHVsdXpkemQiLCJlbWFpbCI6Imx1bHVAZ21haWwuY29tIiwiaWRVc2VyIjoxMSwidG9rZW4iOm51bGx9LCJpYXQiOjE2NTM4NDIyMTAsImV4cCI6MTY1Mzg0NTgxMH0.pFwbzgdWZ_gngDhv6hC272ln-fbLD5j3n-0txprJbHw",
									"type": "string"
								}
							]
						},
						"method": "GET",
						"header": [],
						"url": {
							"raw": "localhost:3000/api/users/",
							"host": [
								"localhost"
							],
							"port": "3000",
							"path": [
								"api",
								"users",
								""
							]
						}
					},
					"response": []
				},
				{
					"name": "createUser OK",
					"event": [
						{
							"listen": "test",
							"script": {
								"exec": [
									"pm.test(\"Status code is 200\", function () {\r",
									"    pm.response.to.have.status(200);\r",
									"});"
								],
								"type": "text/javascript"
							}
						}
					],
					"request": {
						"auth": {
							"type": "bearer"
						},
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"pseudo\":\"toto123\",\r\n    \"email\": \"toto123@gmail.com\",\r\n    \"password\":\"Azerty123.\",\r\n    \"roles\": \"user\"\r\n\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "localhost:3000/api/users/",
							"host": [
								"localhost"
							],
							"port": "3000",
							"path": [
								"api",
								"users",
								""
							]
						}
					},
					"response": []
				},
				{
					"name": "createUser ADMIN OK Copy",
					"event": [
						{
							"listen": "test",
							"script": {
								"exec": [
									"pm.test(\"Status code is 200\", function () {\r",
									"    pm.response.to.have.status(200);\r",
									"});"
								],
								"type": "text/javascript"
							}
						}
					],
					"request": {
						"auth": {
							"type": "bearer"
						},
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"pseudo\":\"admin\",\r\n    \"email\": \"admin@gmail.com\",\r\n    \"password\":\"azeqsd12A3.\",\r\n    \"roles\": \"admin\"\r\n\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "localhost:3000/api/users/",
							"host": [
								"localhost"
							],
							"port": "3000",
							"path": [
								"api",
								"users",
								""
							]
						}
					},
					"response": []
				},
				{
					"name": "createUser Pseudo Already Used",
					"event": [
						{
							"listen": "test",
							"script": {
								"exec": [
									"pm.test(\"Status code is 405\", function () {\r",
									"    pm.response.to.have.status(405);\r",
									"});\r",
									"pm.test(\"Body is correct : A person with this pseudo already exist, please provide another pseudo\", function () {\r",
									"    pm.expect(pm.response.text()).to.include(\"A person with this pseudo already exist, please provide another pseudo\");\r",
									"});"
								],
								"type": "text/javascript"
							}
						}
					],
					"request": {
						"auth": {
							"type": "bearer"
						},
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"pseudo\":\"lulua\",\r\n    \"email\": \"lulua@gmail.com\",\r\n    \"password\":\"aaaAEZ12.\",\r\n    \"roles\": \"user\"\r\n\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "localhost:3000/api/users/",
							"host": [
								"localhost"
							],
							"port": "3000",
							"path": [
								"api",
								"users",
								""
							]
						}
					},
					"response": []
				},
				{
					"name": "createUser Pseudo not long enough",
					"event": [
						{
							"listen": "test",
							"script": {
								"exec": [
									"pm.test(\"Status code is 400\", function () {\r",
									"    pm.response.to.have.status(400);\r",
									"});\r",
									"pm.test(\"Body matches string : Please enter a username with min. 5 chars\", function () {\r",
									"    pm.expect(pm.response.text()).to.include(\"Please enter a username with min. 5 chars\");\r",
									"});"
								],
								"type": "text/javascript"
							}
						}
					],
					"request": {
						"auth": {
							"type": "bearer"
						},
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"pseudo\":\"lu\",\r\n    \"email\": \"lulu1@gmail.com\",\r\n    \"password\":\"aaaAAAA12.\",\r\n    \"roles\": \"user\"\r\n\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "localhost:3000/api/users/",
							"host": [
								"localhost"
							],
							"port": "3000",
							"path": [
								"api",
								"users",
								""
							]
						}
					},
					"response": []
				},
				{
					"name": "createUser Email Already Used",
					"event": [
						{
							"listen": "test",
							"script": {
								"exec": [
									"pm.test(\"Status code is 405\", function () {\r",
									"    pm.response.to.have.status(405);\r",
									"});\r",
									"pm.test(\"Body matches string : A person with this email already exist, please provide another email\", function () {\r",
									"    pm.expect(pm.response.text()).to.include(\"A person with this email already exist, please provide another email\");\r",
									"});"
								],
								"type": "text/javascript"
							}
						}
					],
					"request": {
						"auth": {
							"type": "bearer"
						},
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"pseudo\":\"lulua1\",\r\n    \"email\": \"lulu@gmail.com\",\r\n    \"password\":\"aaaAAAAA123.\",\r\n    \"roles\": \"user\"\r\n\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "localhost:3000/api/users/",
							"host": [
								"localhost"
							],
							"port": "3000",
							"path": [
								"api",
								"users",
								""
							]
						}
					},
					"response": []
				},
				{
					"name": "createUser Email Not Correct",
					"event": [
						{
							"listen": "test",
							"script": {
								"exec": [
									"pm.test(\"Status code is 400\", function () {\r",
									"    pm.response.to.have.status(400);\r",
									"});\r",
									"pm.test(\"Body matches string : Please enter a valid email\", function () {\r",
									"    pm.expect(pm.response.text()).to.include(\"Please enter a valid email\");\r",
									"});"
								],
								"type": "text/javascript"
							}
						}
					],
					"request": {
						"auth": {
							"type": "bearer"
						},
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"pseudo\":\"lulua1234\",\r\n    \"email\": \"lulugmail.com\",\r\n    \"password\":\"aaaAAAAA123A.\",\r\n    \"roles\": \"user\"\r\n\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "localhost:3000/api/users/",
							"host": [
								"localhost"
							],
							"port": "3000",
							"path": [
								"api",
								"users",
								""
							]
						}
					},
					"response": []
				},
				{
					"name": "createUser Password not long enough",
					"event": [
						{
							"listen": "test",
							"script": {
								"exec": [
									"pm.test(\"Status code is 400\", function () {\r",
									"    pm.response.to.have.status(400);\r",
									"});\r",
									"pm.test(\"Body is correct : valid password\", function () {\r",
									"    pm.expect(pm.response.text()).to.include(\"PLease enter a valid password \");;\r",
									"});\r",
									""
								],
								"type": "text/javascript"
							}
						}
					],
					"request": {
						"auth": {
							"type": "bearer"
						},
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"pseudo\":\"lulua2\",\r\n    \"email\": \"lulu2@gmail.com\",\r\n    \"password\":\"aaaAs.\",\r\n    \"roles\": \"user\"\r\n\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "localhost:3000/api/users/",
							"host": [
								"localhost"
							],
							"port": "3000",
							"path": [
								"api",
								"users",
								""
							]
						}
					},
					"response": []
				},
				{
					"name": "createUser Password not ok",
					"event": [
						{
							"listen": "test",
							"script": {
								"exec": [
									"pm.test(\"Status code is 400\", function () {\r",
									"    pm.response.to.have.status(400);\r",
									"});\r",
									"pm.test(\"Body is correct : valid password\", function () {\r",
									"    pm.expect(pm.response.text()).to.include(\"PLease enter a valid password :\");\r",
									"});\r",
									""
								],
								"type": "text/javascript"
							}
						}
					],
					"request": {
						"auth": {
							"type": "bearer"
						},
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\r\n    \"pseudo\":\"lulua2\",\r\n    \"email\": \"lulu2@gmail.com\",\r\n    \"password\":\"aaaAAAAa\",\r\n    \"roles\": \"user\"\r\n\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "localhost:3000/api/users/",
							"host": [
								"localhost"
							],
							"port": "3000",
							"path": [
								"api",
								"users",
								""
							]
						}
					},
					"response": []
				},
				{
					"name": "getUserByUserId",
					"event": [
						{
							"listen": "prerequest",
							"script": {
								"exec": [
									"pm.environment.set(\"data\", {\r",
									"        \"pseudo\": \"henri\",\r",
									"        \"email\": \"henri@gmail.com\",\r",
									"        \"idUser\": 2\r",
									"    });"
								],
								"type": "text/javascript"
							}
						},
						{
							"listen": "test",
							"script": {
								"exec": [
									"pm.test(\"Status code is 200\", function () {\r",
									"    pm.response.to.have.status(200);\r",
									"});\r",
									"pm.test(\"Regarde si data conatins User Id : 2 \", function () {\r",
									"    var test = pm.environment.get(\"data\");\r",
									"    var jsonData = pm.response.json();\r",
									"    pm.expect(jsonData.data).to.eql(test);\r",
									"\r",
									"});"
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
									"value": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJyZXN1bHQiOnsicHNldWRvIjoibHVsdXpkemQiLCJlbWFpbCI6Imx1bHVAZ21haWwuY29tIiwiaWRVc2VyIjoxMSwidG9rZW4iOm51bGx9LCJpYXQiOjE2NTM1OTE0ODgsImV4cCI6MTY1MzU5NTA4OH0.40-AJgc7g4YgNlIv5H5XZ9Nid8QuaIOdewK3uzOvG-Y",
									"type": "string"
								}
							]
						},
						"method": "GET",
						"header": [],
						"url": {
							"raw": "localhost:3000/api/users/2",
							"host": [
								"localhost"
							],
							"port": "3000",
							"path": [
								"api",
								"users",
								"2"
							]
						}
					},
					"response": []
				},
				{
					"name": "login",
					"event": [
						{
							"listen": "test",
							"script": {
								"exec": [
									"pm.test(\"Status code is 200\", function () {\r",
									"    pm.response.to.have.status(200);\r",
									"});\r",
									"pm.test(\"Body matches string\", function () {\r",
									"            pm.expect(pm.response.text()).to.include(  1, \"Login successfully\",\r",
									"         200, \"admin\");\r",
									"        });\r",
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
							"raw": "{\r\n    \"pseudo\":\"lullu\",\r\n    \"password\":\"lululu\"\r\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "localhost:3000/api/users/login",
							"host": [
								"localhost"
							],
							"port": "3000",
							"path": [
								"api",
								"users",
								"login"
							]
						}
					},
					"response": []
				},
				{
					"name": "deleteUser",
					"request": {
						"auth": {
							"type": "bearer",
							"bearer": [
								{
									"key": "token",
									"value": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJyZXN1bHQiOnsicHNldWRvIjoibHVsbHUiLCJlbWFpbCI6Imx1bHUiLCJpZFVzZXIiOjEsInRva2VuIjpudWxsLCJyb2xlcyI6ImFkbWluIn0sImlhdCI6MTY2MTcyNTc1MCwiZXhwIjoxNjYxNzI5MzUwfQ.OegiolcOGG8OAVg_iRyHbVL9G3p5fLoVtEBEqZcqqUw",
									"type": "string"
								}
							]
						},
						"method": "DELETE",
						"header": [],
						"url": {
							"raw": "localhost:3000/api/users/5",
							"host": [
								"localhost"
							],
							"port": "3000",
							"path": [
								"api",
								"users",
								"5"
							]
						}
					},
					"response": []
				}
			],
			"description": "Tous les test et requêtes pour lesuser stokées dans la bdd"
		},
		{
			"name": "Brewery",
			"item": [
				{
					"name": "GET ALL BREWERY",
					"event": [
						{
							"listen": "test",
							"script": {
								"exec": [
									"\r",
									"\r",
									"pm.test(\"Status code is 200\", function () {\r",
									"    pm.response.to.have.status(200);\r",
									"});"
								],
								"type": "text/javascript"
							}
						}
					],
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "localhost:3000/api/brewery/",
							"host": [
								"localhost"
							],
							"port": "3000",
							"path": [
								"api",
								"brewery",
								""
							]
						}
					},
					"response": []
				},
				{
					"name": "GET BREWERY BY ID",
					"event": [
						{
							"listen": "test",
							"script": {
								"exec": [
									"pm.test(\"Status code is 200\", function () {\r",
									"    pm.response.to.have.status(200);\r",
									"});"
								],
								"type": "text/javascript"
							}
						}
					],
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "localhost:3000/api/brewery/id/1",
							"host": [
								"localhost"
							],
							"port": "3000",
							"path": [
								"api",
								"brewery",
								"id",
								"1"
							]
						}
					},
					"response": []
				},
				{
					"name": "GET BREWERY CONTAINS",
					"event": [
						{
							"listen": "test",
							"script": {
								"exec": [
									"pm.test(\"Status code is 200\", function () {\r",
									"    pm.response.to.have.status(200);\r",
									"});"
								],
								"type": "text/javascript"
							}
						}
					],
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "localhost:3000/api/brewery/A",
							"host": [
								"localhost"
							],
							"port": "3000",
							"path": [
								"api",
								"brewery",
								"A"
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "HelloWorld",
			"request": {
				"method": "GET",
				"header": [],
				"url": {
					"raw": "localhost:3000/api/",
					"host": [
						"localhost"
					],
					"port": "3000",
					"path": [
						"api",
						""
					]
				}
			},
			"response": []
		}
	],
	"variable": [
		{
			"key": "token",
			"value": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJyZXN1bHQiOnsicHNldWRvIjoibHVsbHUiLCJlbWFpbCI6Imx1bHUiLCJpZFVzZXIiOjEsInRva2VuIjpudWxsLCJyb2xlcyI6ImFkbWluIn0sImlhdCI6MTY2MTczMjE5MiwiZXhwIjoxNjYxNzM1NzkyfQ.YbuBLCgxaKVUrK_yUOxJvJ4egy2_7qOnUhj42SPbn3g"
		}
	]
}`