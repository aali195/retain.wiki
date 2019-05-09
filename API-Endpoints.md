
# API Endpoints
This section includes all the public API endpoints that can be used for 3rd party extensions. 

A UI for the API is provided through the Django REST framework and can be accessed using any internet browser. Navigating to the link will lead to a page where the endpoint resides. Use the same fields shown for whatever calls that you plan on making.

To access the UI, simple add `/api/v1/` to the URL followed by the endpoint.

## Authentication
Retain uses Session and token authentication and requires the user to be authenticated to make use of these end points.

Registration is currently not supported but may be added in the future.

### Login
Description: Used to get a Token for authentication.

Endpoint: `/auth/login/ `

Example request content:
```
{
	"username":"person", 
	"password":"123456",
}
```
Response:
```
{
	"key":"e8b6762073f931f81f7059715e74103528a76b08"
}
```

Use this token when interacting with all the other endpoints.
### Logout

Description: Calls Django logout method and delete the Token object  
assigned to the current User object.

Endpoint: `/auth/logout/ `

## User Related

### Get user settings
Description: Used to get a the user settings.

Endpoint: `/user/settings `

### Update (PUT/PATCH) user settings
Description: Used to update user settings via PUT or PATCH requests.

Endpoint: `/user/settings `

Example request content:
```
{
    "user": 2,
    "active_collection": 2,
    "review_num": 5
}
```
Response (confirmation):
```
{
    "user": 2,
    "active_collection": 2,
    "review_num": 5
}
```
### Get user subscriptions
Description: Used to get list of user subscriptions.

Endpoint: `/user/subscriptions/`

Example response:
```
[  
	{  
		"user":  2,  
		"collection":  3,  
		"sub_date":  "2019-04-03T08:38:37.095487Z",  
		"completed_count":  0,  
		"rating":  5  
	},  
	{  
		"user":  2,  
		"collection":  2,  
		"sub_date":  "2019-04-03T08:38:46.497452Z",  
		"completed_count":  0,  
		"rating":  5  
	} 
]
```
### Add new subscription
Description: Used to add a new collection subscription for the user.

Endpoint: `/user/subscriptions/`

Example request content:
```
{
    "collection": 3
}
```
Response:
```
[  
	{  
		"user":  2,  
		"collection":  3,  
		"sub_date":  "2019-04-03T08:38:37.095487Z",  
		"completed_count":  0,  
		"rating":  5  
	},  
	{  
		"user":  2,  
		"collection":  2,  
		"sub_date":  "2019-04-03T08:38:46.497452Z",  
		"completed_count":  0,  
		"rating":  5  
	} 
	{  
		"user":  2,  
		"collection":  3,  
		"sub_date":  "2019-05-03T08:38:46.497452Z",  
		"completed_count":  0,  
		"rating":  5  
	} 
]
```

## Collection Related

### Get all visible collections
Description: Used to get a list of all visible collections.

Endpoint: `/auth/collections/ `

Example response:
```
[  
	{  
		"id":  4,  
		"title":  "This is a placeholder 1",  		
		"creator":  2,  
		"image":  "http://localhost:8000/media/no-image.png",  
		"description":  "",  
		"size":  10,  
		"upload_date":  "2019-04-03T08:37:14Z",  
		"last_update":  "2019-04-03T08:37:14Z",  
		"rating":  0  
	},  
	{  
		"id":  12,  
		"title":  "This is a placeholder 9",  
		"creator":  2,  
		"image":  "http://localhost:8000/media/no-image.png",  
		"description":  "",  
		"size":  10,  
		"upload_date":  "2019-04-03T08:37:47Z",  
		"last_update":  "2019-04-03T08:37:47Z",  "rating":  0  
	},
]
```
### Get statements of visible collection
Description: Used to get a list of all 


Endpoint: `/collections/[collection_id_here]/statements/ `
Example endpoint: `/collections/1/statements/`

Example response:
```
[  
	{  
		"id":  15,  
		"collection":  1,  
		"image":  "http://localhost:8000/media/statements/2019/04/number15.jpg",  
		"statement":  "1x15=15",  
		"question":  "1x15",  
		"answer":  "15"  
	},  
	{  
		"id":  14,  
		"collection":  1,  
		"image":  "http://localhost:8000/media/statements/2019/04/number14.jpg",  
		"statement":  "1x14=14",  
		"question":  "1x14",  
		"answer":  "14"  
	}, 
]
```
### Get collections created by user
Description: Used to get a list of all collections created by the user.

Endpoint: `/user/collections/ `

Example response:
```
[  
	{  
		"id":  2,  
		"title":  "Japanese N5 Vocab",  
		"creator":  2,  
		"image":  "http://localhost:8000/media/collections/2019/04/no-image.png",  
		"description":  "Lorem ipsum dolor .",  
		"size":  10,  
		"upload_date":  "2019-04-03T08:36:16Z",  
		"last_update":  "2019-04-03T08:36:16Z",  
		"rating":  5  
	},  
	{  
		"id":  12,  
		"title":  "This is a placeholder 9",  
		"creator":  2,  
		"image":  "http://localhost:8000/media/no-image.png",  
		"description":  "",  
		"size":  10,  
		"upload_date":  "2019-04-03T08:37:47Z",  
		"last_update":  "2019-04-03T08:37:47Z",  
		"rating":  0  
	},
```
### Add new statements for created collections
Description: Used to add new statements to user created collections

Endpoint: `/collections/[collection_id_here]/statements/ `
Example endpoint: `/collections/1/statements/`

Example request content:
```
{
    "collection": 1,
    "statement": "test text",
    "question": "test question",
    "answer": "test answer"
}
```
Response (confirmation):
```
{
    "collection": 1,
    "statement": "test text",
    "question": "test question",
    "answer": "test answer"
}
```

## Learning Session

### Get statement to learn
Description: Used to get next statement to learn.

Endpoint: `/user/progress/learn/ `

Example response:
```
[  
	{  
		"id":  11,  
		"collection":  1,  
		"image":  "http://localhost:8000/media/statements/2019/04/number11.jpg",  
		"statement":  "1x11=11",  
		"question":  "1x11",  
		"answer":  "11"  
	}  
]
```
### Create progress for statement
Description: Used to learn a new statement (has to be the next in order).

Endpoint: `/user/progress/learn/ `

Example request content:
```
{
    "note": "test note, can be left out",
    "statement_id": 11
}
```
Response (confirmation):
```
{
    "note": "test note, can be left out",
    "statement_id": 11
}
```

## Review Session

### Get statement to review
Description: Used to get the next statement to review.

Endpoint: `/user/progress/review/ `

Response:
```
{  
	"progress_id":  15,  
	"statement_id":  11,  
	"image":  "/media/statements/2019/04/number11.jpg",  
	"statement":  "1x11=11", 
	"question":  "1x11",  
	"answer":  "11",  
	"note":  "N/A",  
	"wrong_answer_1":  "3",  
	"wrong_answer_2":  "8",  
	"wrong_answer_3":  "7"  
}
```
### Update statement progress
Description: Used to update the progress of the next statement to review.

Endpoint: `/user/progress/review/ `

Example request content:
```
{
    "is_correct": true,
    "statement_id": 11
}
```
Response (confirmation):
```
{
    "is_correct": true,
    "statement_id": 11
}
```
