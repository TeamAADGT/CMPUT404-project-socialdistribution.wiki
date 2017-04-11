# Authors

# Friend Requests
## POST /service/friendrequests/
Sends to the server an author and the person that author would like to befriend.

Example Query
```
{
    "query":"friendrequest",
    "author": {
        "id":"http://127.0.0.1:8000/author/4025b419-5a3c-4538-9220-d55a2c0cad7e",
        "host":"http://127.0.0.1:8000/",
        "displayName":"Nice Raccoon",
        "url":"http://127.0.0.1:8000/author/4025b419-5a3c-4538-9220-d55a2c0cad7e",
    },
    "friend": {
        "id":"http://127.0.0.1:8000/author/bd81ae42-98b5-46f6-b87f-b60cf3a39734",
        "host":"http://127.0.0.1:8000/",
        "displayName":"Exceptional Meow",
        "url":"http://127.0.0.1:8000/author/4025b419-5a3c-4538-9220-d55a2c0cad7e",
    }
}
```

# Posts
## GET /service/posts/ 

## GET /service/posts/{id}/ 

## POST /service/posts/{id}/ 

## GET /service/posts/{id}/comments/
Returns all the comments on a given post

Example of a successful GET:
```
{        
    "query": "comments",
    "count": 1,
    "size": 100,
    "next": null,
    "previous": null,
    "comments":[{
        "id": "4312dbf4-a0b1-472b-8ceb-82ca96d6eefc",
        "author": {
            "id": "http://127.0.0.1:8000/service/author/eab83f72-d839-471f-881c-0e5d939e13c0",
            "host": "http://127.0.0.1:8000/service/",
            "displayName": "bob bob",
            "url": "http://127.0.0.1:8000/service/author/eab83f72-d839-471f-881c-0e5d939e13c0",
            "github": ""
        },
        "comment": "test",
        "published": "2017-04-10T21:02:53.960530Z",
        "contentType": "text/markdown"
    }]
}
```

## POST /service/posts/{id}/comments/ 
Will post a comment to the specified post if allowed to

Example of a POST:
```
{
    "query": "addComment",
    "post":"http://127.0.0.1:8000/posts/78da24d0-413d-410b-a550-e559ff89c802/",
    "comment":{
        "id": "4312dbf4-a0b1-472b-8ceb-82ca96d6eefc",
        "author": {
            "id": "http://127.0.0.1:8000/service/author/eab83f72-d839-471f-881c-0e5d939e13c0",
            "host": "http://127.0.0.1:8000/service/",
            "displayName": "bob bob",
            "url": "http://127.0.0.1:8000/service/author/eab83f72-d839-471f-881c-0e5d939e13c0",
            "github": ""
        },
        "comment": "test",
        "published": "2017-04-10T21:02:53.960530Z",
        "contentType": "text/markdown"
    }
}
```

If the POST is allowed:
```
{
    "query": "addComment",
    "success": true,
    "message":"Comment Added"
}
```

If the POST isn't allowed:
```
{
   "query": "addComment",
   "success": false,
   "message":"Comment not allowed"
}
```