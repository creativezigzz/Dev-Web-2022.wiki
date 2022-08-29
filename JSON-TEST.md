![image](https://user-images.githubusercontent.com/64020049/187101270-395fe8a2-94cc-4268-989b-fe7022b6b5e9.png)
`{
	"id": "93c79192-8d87-494b-816e-fce8c81b4848",
	"name": "Quinzaine",
	"timestamp": "2022-08-29T00:17:42.546Z",
	"collection_id": "14989519-6f79e04d-6246-4146-8df6-e7e94d5db8d4",
	"folder_id": 0,
	"environment_id": "0",
	"totalPass": 34,
	"totalFail": 3,
	"results": [
		{
			"id": "85b0deff-426f-401b-b110-e535c36091a0",
			"name": "GET ALL BEER",
			"url": "http://localhost:3000/api/beers/",
			"time": 9,
			"responseCode": {
				"code": 200,
				"name": "OK"
			},
			"tests": {
				"Success = 1 ": true,
				"Status code is 200": true,
				"Body matches string": true
			},
			"testPassFailCounts": {
				"Success = 1 ": {
					"pass": 1,
					"fail": 0
				},
				"Status code is 200": {
					"pass": 1,
					"fail": 0
				},
				"Body matches string": {
					"pass": 1,
					"fail": 0
				}
			},
			"times": [
				9
			],
			"allTests": [
				{
					"Success = 1 ": true,
					"Status code is 200": true,
					"Body matches string": true
				}
			]
		},
		{
			"id": "54ecf2c1-5da0-4dc6-a7ef-dfd7c02cba01",
			"name": "GET BEER BY NOT EXISTING",
			"url": "http://localhost:3000/api/beers/id/2",
			"time": 6,
			"responseCode": {
				"code": 404,
				"name": "Not Found"
			},
			"tests": {
				"Status code is 404": true
			},
			"testPassFailCounts": {
				"Status code is 404": {
					"pass": 1,
					"fail": 0
				}
			},
			"times": [
				6
			],
			"allTests": [
				{
					"Status code is 404": true
				}
			]
		},
		{
			"id": "f2119c35-34aa-404e-a7c0-f2ff4a564f1b",
			"name": "GET BEER BY ID OK",
			"url": "http://localhost:3000/api/beers/id/5",
			"time": 6,
			"responseCode": {
				"code": 200,
				"name": "OK"
			},
			"tests": {
				"Status code is 200": true,
				"Regarde si data conatins Beer id : 5 => Blanche Neuve": true
			},
			"testPassFailCounts": {
				"Status code is 200": {
					"pass": 1,
					"fail": 0
				},
				"Regarde si data conatins Beer id : 5 => Blanche Neuve": {
					"pass": 1,
					"fail": 0
				}
			},
			"times": [
				6
			],
			"allTests": [
				{
					"Status code is 200": true,
					"Regarde si data conatins Beer id : 5 => Blanche Neuve": true
				}
			]
		},
		{
			"id": "60fd0b82-d43f-4bf5-8e3b-0d7598ac4f41",
			"name": "ADD NEW BEER",
			"url": "http://localhost:3000/api/beers/",
			"time": 9,
			"responseCode": {
				"code": 201,
				"name": "Created"
			},
			"tests": {
				"Successful POST request": true
			},
			"testPassFailCounts": {
				"Successful POST request": {
					"pass": 1,
					"fail": 0
				}
			},
			"times": [
				9
			],
			"allTests": [
				{
					"Successful POST request": true
				}
			]
		},
		{
			"id": "0533afab-fc8f-44d8-a818-f7de471565a3",
			"name": "GET BEER IF CONTAIN OK",
			"url": "http://localhost:3000/api/beers/Blanche",
			"time": 5,
			"responseCode": {
				"code": 200,
				"name": "OK"
			},
			"tests": {
				"Status code is 200": true,
				"Get Blanche Neuve": true
			},
			"testPassFailCounts": {
				"Status code is 200": {
					"pass": 1,
					"fail": 0
				},
				"Get Blanche Neuve": {
					"pass": 1,
					"fail": 0
				}
			},
			"times": [
				5
			],
			"allTests": [
				{
					"Status code is 200": true,
					"Get Blanche Neuve": true
				}
			]
		},
		{
			"id": "27411e83-eb12-4450-bbce-b2f43bfa8667",
			"name": "GET BEER IF CONTAIN NOT EXISTING",
			"url": "http://localhost:3000/api/beers/Blancheaaaa",
			"time": 4,
			"responseCode": {
				"code": 200,
				"name": "OK"
			},
			"tests": {
				"Status code is 200": true,
				"Get Array Vide": true
			},
			"testPassFailCounts": {
				"Status code is 200": {
					"pass": 1,
					"fail": 0
				},
				"Get Array Vide": {
					"pass": 1,
					"fail": 0
				}
			},
			"times": [
				4
			],
			"allTests": [
				{
					"Status code is 200": true,
					"Get Array Vide": true
				}
			]
		},
		{
			"id": "519778c1-b49e-46a6-b109-5944eaa9da68",
			"name": "DELETE BEER BY ID OK",
			"url": "http://localhost:3000/api/beers/id/15",
			"time": 9,
			"responseCode": {
				"code": 200,
				"name": "OK"
			},
			"tests": {
				"Status code is 200": true
			},
			"testPassFailCounts": {
				"Status code is 200": {
					"pass": 1,
					"fail": 0
				}
			},
			"times": [
				9
			],
			"allTests": [
				{
					"Status code is 200": true
				}
			]
		},
		{
			"id": "1f75081c-abe9-4728-a0bd-f78ae56ae089",
			"name": "DELETE BEER BY ID NOT OK",
			"url": "http://localhost:3000/api/beers/id/17122",
			"time": 5,
			"responseCode": {
				"code": 404,
				"name": "Not Found"
			},
			"tests": {
				"Status code is 404": true
			},
			"testPassFailCounts": {
				"Status code is 404": {
					"pass": 1,
					"fail": 0
				}
			},
			"times": [
				5
			],
			"allTests": [
				{
					"Status code is 404": true
				}
			]
		},
		{
			"id": "487d8848-808d-4fa8-b0f7-26eef15cf44a",
			"name": "UPDATE BEER BY ID",
			"url": "http://localhost:3000/api/beers/id/7",
			"time": 8,
			"responseCode": {
				"code": 200,
				"name": "OK"
			},
			"tests": {
				"Status code is 200": true
			},
			"testPassFailCounts": {
				"Status code is 200": {
					"pass": 1,
					"fail": 0
				}
			},
			"times": [
				8
			],
			"allTests": [
				{
					"Status code is 200": true
				}
			]
		},
		{
			"id": "e04115af-d906-4d99-b00e-6273d3510e7f",
			"name": "getUsers",
			"url": "http://localhost:3000/api/users/",
			"time": 4,
			"responseCode": {
				"code": 200,
				"name": "OK"
			},
			"tests": {
				"Status code is 200": true,
				"Body matches string lullu,henri,lulua": true
			},
			"testPassFailCounts": {
				"Status code is 200": {
					"pass": 1,
					"fail": 0
				},
				"Body matches string lullu,henri,lulua": {
					"pass": 1,
					"fail": 0
				}
			},
			"times": [
				4
			],
			"allTests": [
				{
					"Status code is 200": true,
					"Body matches string lullu,henri,lulua": true
				}
			]
		},
		{
			"id": "b798f4cc-7e0e-4610-b824-cf99bd97b843",
			"name": "createUser OK",
			"url": "http://localhost:3000/api/users/",
			"time": 60,
			"responseCode": {
				"code": 405,
				"name": "Method Not Allowed"
			},
			"tests": {
				"Status code is 200": false
			},
			"testPassFailCounts": {
				"Status code is 200": {
					"pass": 0,
					"fail": 1
				}
			},
			"times": [
				60
			],
			"allTests": [
				{
					"Status code is 200": false
				}
			]
		},
		{
			"id": "f0316275-2986-4fd0-a89e-8cc700111456",
			"name": "createUser ADMIN OK Copy",
			"url": "http://localhost:3000/api/users/",
			"time": 59,
			"responseCode": {
				"code": 405,
				"name": "Method Not Allowed"
			},
			"tests": {
				"Status code is 200": false
			},
			"testPassFailCounts": {
				"Status code is 200": {
					"pass": 0,
					"fail": 1
				}
			},
			"times": [
				59
			],
			"allTests": [
				{
					"Status code is 200": false
				}
			]
		},
		{
			"id": "6f3f1e47-2063-4281-b9c8-802d5bdefbfb",
			"name": "createUser Pseudo Already Used",
			"url": "http://localhost:3000/api/users/",
			"time": 59,
			"responseCode": {
				"code": 405,
				"name": "Method Not Allowed"
			},
			"tests": {
				"Status code is 405": true,
				"Body is correct : A person with this pseudo already exist, please provide another pseudo": true
			},
			"testPassFailCounts": {
				"Status code is 405": {
					"pass": 1,
					"fail": 0
				},
				"Body is correct : A person with this pseudo already exist, please provide another pseudo": {
					"pass": 1,
					"fail": 0
				}
			},
			"times": [
				59
			],
			"allTests": [
				{
					"Status code is 405": true,
					"Body is correct : A person with this pseudo already exist, please provide another pseudo": true
				}
			]
		},
		{
			"id": "1da8d99e-ac0c-4fee-8d20-5f9858a7f96a",
			"name": "createUser Pseudo not long enough",
			"url": "http://localhost:3000/api/users/",
			"time": 4,
			"responseCode": {
				"code": 400,
				"name": "Bad Request"
			},
			"tests": {
				"Status code is 400": true,
				"Body matches string : Please enter a username with min. 5 chars": true
			},
			"testPassFailCounts": {
				"Status code is 400": {
					"pass": 1,
					"fail": 0
				},
				"Body matches string : Please enter a username with min. 5 chars": {
					"pass": 1,
					"fail": 0
				}
			},
			"times": [
				4
			],
			"allTests": [
				{
					"Status code is 400": true,
					"Body matches string : Please enter a username with min. 5 chars": true
				}
			]
		},
		{
			"id": "770be919-a169-4866-a495-14b55f8da02d",
			"name": "createUser Email Already Used",
			"url": "http://localhost:3000/api/users/",
			"time": 58,
			"responseCode": {
				"code": 405,
				"name": "Method Not Allowed"
			},
			"tests": {
				"Status code is 405": true,
				"Body matches string : A person with this email already exist, please provide another email": false
			},
			"testPassFailCounts": {
				"Status code is 405": {
					"pass": 1,
					"fail": 0
				},
				"Body matches string : A person with this email already exist, please provide another email": {
					"pass": 0,
					"fail": 1
				}
			},
			"times": [
				58
			],
			"allTests": [
				{
					"Status code is 405": true,
					"Body matches string : A person with this email already exist, please provide another email": false
				}
			]
		},
		{
			"id": "9486ca52-85c1-429f-a2d1-88e7f64e8cc3",
			"name": "createUser Email Not Correct",
			"url": "http://localhost:3000/api/users/",
			"time": 5,
			"responseCode": {
				"code": 400,
				"name": "Bad Request"
			},
			"tests": {
				"Status code is 400": true,
				"Body matches string : Please enter a valid email": true
			},
			"testPassFailCounts": {
				"Status code is 400": {
					"pass": 1,
					"fail": 0
				},
				"Body matches string : Please enter a valid email": {
					"pass": 1,
					"fail": 0
				}
			},
			"times": [
				5
			],
			"allTests": [
				{
					"Status code is 400": true,
					"Body matches string : Please enter a valid email": true
				}
			]
		},
		{
			"id": "aa5463cd-fb43-48fb-a2ad-3ab9302d3246",
			"name": "createUser Password not long enough",
			"url": "http://localhost:3000/api/users/",
			"time": 4,
			"responseCode": {
				"code": 400,
				"name": "Bad Request"
			},
			"tests": {
				"Status code is 400": true,
				"Body is correct : valid password": true
			},
			"testPassFailCounts": {
				"Status code is 400": {
					"pass": 1,
					"fail": 0
				},
				"Body is correct : valid password": {
					"pass": 1,
					"fail": 0
				}
			},
			"times": [
				4
			],
			"allTests": [
				{
					"Status code is 400": true,
					"Body is correct : valid password": true
				}
			]
		},
		{
			"id": "3c95b367-fa17-4579-b8b6-100f92ff6425",
			"name": "createUser Password not ok",
			"url": "http://localhost:3000/api/users/",
			"time": 4,
			"responseCode": {
				"code": 400,
				"name": "Bad Request"
			},
			"tests": {
				"Status code is 400": true,
				"Body is correct : valid password": true
			},
			"testPassFailCounts": {
				"Status code is 400": {
					"pass": 1,
					"fail": 0
				},
				"Body is correct : valid password": {
					"pass": 1,
					"fail": 0
				}
			},
			"times": [
				4
			],
			"allTests": [
				{
					"Status code is 400": true,
					"Body is correct : valid password": true
				}
			]
		},
		{
			"id": "521ce572-290b-4e4d-ae80-e49bd8d513b6",
			"name": "getUserByUserId",
			"url": "http://localhost:3000/api/users/2",
			"time": 5,
			"responseCode": {
				"code": 200,
				"name": "OK"
			},
			"tests": {
				"Status code is 200": true,
				"Regarde si data conatins User Id : 2 ": true
			},
			"testPassFailCounts": {
				"Status code is 200": {
					"pass": 1,
					"fail": 0
				},
				"Regarde si data conatins User Id : 2 ": {
					"pass": 1,
					"fail": 0
				}
			},
			"times": [
				5
			],
			"allTests": [
				{
					"Status code is 200": true,
					"Regarde si data conatins User Id : 2 ": true
				}
			]
		},
		{
			"id": "7ee646f9-2f4b-4f38-bd2b-a7c2c992a0a6",
			"name": "login",
			"url": "http://localhost:3000/api/users/login",
			"time": 59,
			"responseCode": {
				"code": 200,
				"name": "OK"
			},
			"tests": {
				"Status code is 200": true,
				"Body matches string": true
			},
			"testPassFailCounts": {
				"Status code is 200": {
					"pass": 1,
					"fail": 0
				},
				"Body matches string": {
					"pass": 1,
					"fail": 0
				}
			},
			"times": [
				59
			],
			"allTests": [
				{
					"Status code is 200": true,
					"Body matches string": true
				}
			]
		},
		{
			"id": "b9356c88-df3e-4463-a7d7-290db596a41e",
			"name": "deleteUser",
			"url": "http://localhost:3000/api/users/5",
			"time": 4,
			"responseCode": {
				"code": 200,
				"name": "OK"
			},
			"tests": {},
			"testPassFailCounts": {},
			"times": [
				4
			],
			"allTests": [
				{}
			]
		},
		{
			"id": "fe1409be-64cd-4c44-b7bb-a43c1f09d565",
			"name": "GET ALL BREWERY",
			"url": "http://localhost:3000/api/brewery/",
			"time": 5,
			"responseCode": {
				"code": 200,
				"name": "OK"
			},
			"tests": {
				"Status code is 200": true
			},
			"testPassFailCounts": {
				"Status code is 200": {
					"pass": 1,
					"fail": 0
				}
			},
			"times": [
				5
			],
			"allTests": [
				{
					"Status code is 200": true
				}
			]
		},
		{
			"id": "879e3ad6-5a55-4050-bd1f-cd092b6b710c",
			"name": "GET BREWERY BY ID",
			"url": "http://localhost:3000/api/brewery/id/1",
			"time": 5,
			"responseCode": {
				"code": 200,
				"name": "OK"
			},
			"tests": {
				"Status code is 200": true
			},
			"testPassFailCounts": {
				"Status code is 200": {
					"pass": 1,
					"fail": 0
				}
			},
			"times": [
				5
			],
			"allTests": [
				{
					"Status code is 200": true
				}
			]
		},
		{
			"id": "f2494105-02e0-4be6-bd92-2e6559490e96",
			"name": "GET BREWERY CONTAINS",
			"url": "http://localhost:3000/api/brewery/A",
			"time": 5,
			"responseCode": {
				"code": 200,
				"name": "OK"
			},
			"tests": {
				"Status code is 200": true
			},
			"testPassFailCounts": {
				"Status code is 200": {
					"pass": 1,
					"fail": 0
				}
			},
			"times": [
				5
			],
			"allTests": [
				{
					"Status code is 200": true
				}
			]
		},
		{
			"id": "4f441ff6-f631-4833-8c45-29efc0e4190e",
			"name": "HelloWorld",
			"url": "http://localhost:3000/api/",
			"time": 4,
			"responseCode": {
				"code": 200,
				"name": "OK"
			},
			"tests": {},
			"testPassFailCounts": {},
			"times": [
				4
			],
			"allTests": [
				{}
			]
		}
	],
	"count": 1,
	"totalTime": 405,
	"collection": {
		"requests": [
			{
				"id": "85b0deff-426f-401b-b110-e535c36091a0",
				"method": "GET"
			},
			{
				"id": "54ecf2c1-5da0-4dc6-a7ef-dfd7c02cba01",
				"method": "GET"
			},
			{
				"id": "f2119c35-34aa-404e-a7c0-f2ff4a564f1b",
				"method": "GET"
			},
			{
				"id": "60fd0b82-d43f-4bf5-8e3b-0d7598ac4f41",
				"method": "POST"
			},
			{
				"id": "0533afab-fc8f-44d8-a818-f7de471565a3",
				"method": "GET"
			},
			{
				"id": "27411e83-eb12-4450-bbce-b2f43bfa8667",
				"method": "GET"
			},
			{
				"id": "519778c1-b49e-46a6-b109-5944eaa9da68",
				"method": "DELETE"
			},
			{
				"id": "1f75081c-abe9-4728-a0bd-f78ae56ae089",
				"method": "DELETE"
			},
			{
				"id": "487d8848-808d-4fa8-b0f7-26eef15cf44a",
				"method": "PATCH"
			},
			{
				"id": "e04115af-d906-4d99-b00e-6273d3510e7f",
				"method": "GET"
			},
			{
				"id": "b798f4cc-7e0e-4610-b824-cf99bd97b843",
				"method": "POST"
			},
			{
				"id": "f0316275-2986-4fd0-a89e-8cc700111456",
				"method": "POST"
			},
			{
				"id": "6f3f1e47-2063-4281-b9c8-802d5bdefbfb",
				"method": "POST"
			},
			{
				"id": "1da8d99e-ac0c-4fee-8d20-5f9858a7f96a",
				"method": "POST"
			},
			{
				"id": "770be919-a169-4866-a495-14b55f8da02d",
				"method": "POST"
			},
			{
				"id": "9486ca52-85c1-429f-a2d1-88e7f64e8cc3",
				"method": "POST"
			},
			{
				"id": "aa5463cd-fb43-48fb-a2ad-3ab9302d3246",
				"method": "POST"
			},
			{
				"id": "3c95b367-fa17-4579-b8b6-100f92ff6425",
				"method": "POST"
			},
			{
				"id": "521ce572-290b-4e4d-ae80-e49bd8d513b6",
				"method": "GET"
			},
			{
				"id": "7ee646f9-2f4b-4f38-bd2b-a7c2c992a0a6",
				"method": "POST"
			},
			{
				"id": "b9356c88-df3e-4463-a7d7-290db596a41e",
				"method": "DELETE"
			},
			{
				"id": "fe1409be-64cd-4c44-b7bb-a43c1f09d565",
				"method": "GET"
			},
			{
				"id": "879e3ad6-5a55-4050-bd1f-cd092b6b710c",
				"method": "GET"
			},
			{
				"id": "f2494105-02e0-4be6-bd92-2e6559490e96",
				"method": "GET"
			},
			{
				"id": "4f441ff6-f631-4833-8c45-29efc0e4190e",
				"method": "GET"
			}
		]
	}
}`