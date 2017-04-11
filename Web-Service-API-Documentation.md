# Authors
## GET /service/author/posts/ 
Returns all local Posts not set to server-only visibility.

For all public posts, see `GET /service/posts/`.

Example response:
```
{
    "count": 2,
    "posts": [
        {
            "title": "test",
            "source": "http://127.0.0.1:8000/service/posts/19e627d8-33e7-4fc5-8701-da57db633a3b",
            "origin": "http://127.0.0.1:8000/service/posts/19e627d8-33e7-4fc5-8701-da57db633a3b",
            "description": "test",
            "contentType": "text/markdown",
            "content": "test",
            "author": {
                "id": "http://127.0.0.1:8000/service/author/eab83f72-d839-471f-881c-0e5d939e13c0",
                "host": "http://127.0.0.1:8000/service/",
                "displayName": "bob bob",
                "url": "http://127.0.0.1:8000/service/author/eab83f72-d839-471f-881c-0e5d939e13c0",
                "github": ""
            },
            "categories": [],
            "comments": [
                {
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
            ],
            "published": "2017-04-10T21:02:51.003165Z",
            "id": "19e627d8-33e7-4fc5-8701-da57db633a3b",
            "url": "http://127.0.0.1:8000/service/posts/19e627d8-33e7-4fc5-8701-da57db633a3b",
            "visibility": "PUBLIC",
            "visibleTo": [],
            "unlisted": false,
            "next": "http://127.0.0.1:8000/service/posts/19e627d8-33e7-4fc5-8701-da57db633a3b/comments",
            "count": 1,
            "size": 50
        },
        {
            "title": "Hi",
            "source": "http://127.0.0.1:8000/service/posts/c886747e-d1ce-4afc-bbeb-8a85d88ce694",
            "origin": "http://127.0.0.1:8000/service/posts/c886747e-d1ce-4afc-bbeb-8a85d88ce694",
            "description": "I Am",
            "contentType": "text/plain",
            "content": "A Post!",
            "author": {
                "id": "http://127.0.0.1:8000/service/author/eab83f72-d839-471f-881c-0e5d939e13c0",
                "host": "http://127.0.0.1:8000/service/",
                "displayName": "bob bob",
                "url": "http://127.0.0.1:8000/service/author/eab83f72-d839-471f-881c-0e5d939e13c0",
                "github": ""
            },
            "categories": [
                "Wow",
                "Fun"
            ],
            "comments": [],
            "published": "2017-04-10T21:38:52.819887Z",
            "id": "c886747e-d1ce-4afc-bbeb-8a85d88ce694",
            "url": "http://127.0.0.1:8000/service/posts/c886747e-d1ce-4afc-bbeb-8a85d88ce694",
            "visibility": "PRIVATE",
            "visibleTo": [],
            "unlisted": true,
            "next": "http://127.0.0.1:8000/service/posts/c886747e-d1ce-4afc-bbeb-8a85d88ce694/comments",
            "count": 0,
            "size": 50
        }
    ],
    "next": null,
    "query": "posts",
    "size": 100,
    "previous": null
}
```

## GET /service/author/{id}/
Returns details about a local Author specified by id.

*Parameters*
  * id: The ID of the local Author.

Example successful response:
```
{
   "id": "http://127.0.0.1:8000/service/author/447c20fd-6fe2-4ea5-a9f7-2edabe2cc92c/",
   "host": "http://127.0.0.1:8000/service/",
   "displayName": "Test User",
   "url": "http://127.0.0.1:8000/service/author/447c20fd-6fe2-4ea5-a9f7-2edabe2cc92c/",
   "friends": [
    {
     "url": "http://127.0.0.1:8000/service/author/90926f84-1672-4f0f-873e-f2f720ae28f2/"
    }
   ],
   "github": "https://github.com/tester",
   "firstName": "Test",
   "lastName": "User",
   "email": "test@ualberta.ca",
   "bio": "I am a tester."
}
```

## GET /service/author/{id}/friends/
Returns a (possibly empty) list of Authors that are friends with the user specified by id.

*Parameters*
  * id: The ID of the Author (required)

Example successful response:
```
{
    "query":"friends",
    "authors":[
        "http://host3/author/de305d54-75b4-431b-adb2-eb6b9e546013",
        "http://host2/author/ae345d54-75b4-431b-adb2-fb6b9e547891"
    ]
}
```

Example failed response:
```
{
    "detail": "Author not found."
}
```

## POST /service/author/{id}/friends/
Returns a (possibly empty) list of Authors that are friends with the user specified by id. The list of authors returned is bounded by the supplied list of authors; only provided authors that are friends with the given author are returned in the response.

Parameters
  * id: The ID of the Author (required)
  * data: The query

Example input/success response:
```
{
    "query":"friends",
    "author":"<authorid>"
    "authors":[
        "http://host3/author/de305d54-75b4-431b-adb2-eb6b9e546013",
        "http://host2/author/ae345d54-75b4-431b-adb2-fb6b9e547891"
    ]
}
```

## GET /service/author/{id}/posts
Returns all posts of an author that a user is allowed to see, can require authentication.

*Parameters*
  * id: The ID of the local Author. (required)
  * page: The page # of the comments.
  * size: The size of the list of returned comments.
  * ordering: How to order the results

Example response:
```
{
  "count": 1,
  "posts": [
    {
      "title": "Hi",
      "source": "http://127.0.0.1:8000/service/posts/78da24d0-413d-410b-a550-e559ff89c802",
      "origin": "http://127.0.0.1:8000/service/posts/78da24d0-413d-410b-a550-e559ff89c802",
      "description": "Hey",
      "contentType": "text/markdown",
      "content": "Hello Super Nintendo Chalmers!",
      "author": {
        "id": "http://127.0.0.1:8000/service/author/7fde403e-b245-4268-93e5-343d31d0aac7",
        "host": "http://127.0.0.1:8000/service/",
        "displayName": "Ralph Wiggum",
        "url": "http://127.0.0.1:8000/service/author/7fde403e-b245-4268-93e5-343d31d0aac7",
        "github": ""
      },
      "categories": [
        "Simpsons"
      ],
      "comments": [],
      "published": "2017-04-10T21:44:17.624809Z",
      "id": "78da24d0-413d-410b-a550-e559ff89c802",
      "url": "http://127.0.0.1:8000/service/posts/78da24d0-413d-410b-a550-e559ff89c802",
      "visibility": "FOAF",
      "visibleTo": [],
      "unlisted": false,
      "next": "http://127.0.0.1:8000/service/posts/78da24d0-413d-410b-a550-e559ff89c802/comments",
      "count": 0,
      "size": 50
    }
  ],
  "next": null,
  "query": "posts",
  "size": 100,
  "previous": null
}
```

## GET /service/author/{local_id}/friends/{other_host_name}/author/{other_id}
Allows for seeing whether or not two authors on potentially different hosts are friends.

*Parameters*
  * local_id: The ID of the Author local to this server. (required)
  * other_host_name: The host name of the server that's the home of the Author with id of other_id. (required)
  * other_id: The ID of the other Author. May be local to this server, or another server. (required)

Example success query:
```
{
    "query":"friends",
    "friends": true,
    "authors":[
        "http://127.0.0.1:8000/author/447c20fd-6fe2-4ea5-a9f7-2edabe2cc92c",
        "http://127.0.0.1:8000/author/90926f84-1672-4f0f-873e-f2f720ae28f2"
    ]
}
```

Note: "friends" will be set to false if the Authors are not friends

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
Returns all local posts set to public visibility.
    
Does not require authentication.

*Parameters* 
  * page: The page # of the comments.
  * size: The size of the list of returned comments.
  * ordering: How to order the results

Example response:
```
{
    "count": 1,
    "posts": [
        {
            "title": "test",
            "source": "http://127.0.0.1:8000/posts/ab38123f-8290-4902-a5ce-0a4db70ce7c1/",
            "origin": "http://127.0.0.1:8000/posts/ab38123f-8290-4902-a5ce-0a4db70ce7c1/",
            "description": "test",
            "contentType": "text/markdown",
            "content": "test",
            "author": {
                "id": "http://127.0.0.1:8000/service/author/447c20fd-6fe2-4ea5-a9f7-2edabe2cc92c/",
                "host": "http://127.0.0.1:8000/service/",
                "displayName": "bob bob",
                "url": "http://127.0.0.1:8000/service/author/447c20fd-6fe2-4ea5-a9f7-2edabe2cc92c/",
                "github": "https://github.com/tiegan"
            },
            "categories": [],
            "comments": [],
            "published": "2017-04-09T19:48:07.236149Z",
            "id": "ab38123f-8290-4902-a5ce-0a4db70ce7c1",
            "url": "http://127.0.0.1:8000/service/posts/ab38123f-8290-4902-a5ce-0a4db70ce7c1/",
            "visibility": "PUBLIC",
            "visibleTo": [],
            "unlisted": false
        }
    ],
    "next": null,
    "query": "posts",
    "size": 100,
    "previous": null
}
```

## GET /service/posts/{id}/
Returns the local post with the specified ID, if any.

If the local post has an attached image, and the current remote node has permission to view images, the post containing that image is also returned. In other words, this endpoint will always return 0-2 posts.

*Parameters*
  * id: The ID of the Post. (required)

Example Image Post Response:
```
{
  "count": 2,
  "posts": [
    {
      "title": "Connor McDavid",
      "source": "http://127.0.0.1:8000/service/posts/682449e4-0295-418a-864c-c1f64b2a0374",
      "origin": "http://127.0.0.1:8000/service/posts/682449e4-0295-418a-864c-c1f64b2a0374",
      "description": "MVP",
      "contentType": "text/markdown",
      "content": "He's the best.",
      "author": {
        "id": "http://127.0.0.1:8000/service/author/7fde403e-b245-4268-93e5-343d31d0aac7",
        "host": "http://127.0.0.1:8000/service/",
        "displayName": "Ralph Wiggum",
        "url": "http://127.0.0.1:8000/service/author/7fde403e-b245-4268-93e5-343d31d0aac7",
        "github": ""
      },
      "categories": [
        "MVP"
      ],
      "comments": [],
      "published": "2017-04-10T21:50:25.802530Z",
      "id": "682449e4-0295-418a-864c-c1f64b2a0374",
      "url": "http://127.0.0.1:8000/service/posts/682449e4-0295-418a-864c-c1f64b2a0374",
      "visibility": "PUBLIC",
      "visibleTo": [],
      "unlisted": false,
      "next": "http://127.0.0.1:8000/service/posts/682449e4-0295-418a-864c-c1f64b2a0374/comments",
      "count": 0,
      "size": 50
    },
    {
      "title": "Upload",
      "source": "http://127.0.0.1:8000/service/posts/682449e4-0295-418a-864c-c1f64b2a0374",
      "origin": "http://127.0.0.1:8000/service/posts/682449e4-0295-418a-864c-c1f64b2a0374",
      "description": "Upload",
      "contentType": "image/png;base64",
      "content": "(image bytes)"
      "author": {
        "id": "http://127.0.0.1:8000/service/author/7fde403e-b245-4268-93e5-343d31d0aac7",
        "host": "http://127.0.0.1:8000/service/",
        "displayName": "Ralph Wiggum",
        "url": "http://127.0.0.1:8000/service/author/7fde403e-b245-4268-93e5-343d31d0aac7",
        "github": ""
      },
      "categories": [
        "MVP"
      ],
      "comments": [],
      "published": "2017-04-10T21:50:25.830513Z",
      "id": "4ce5f723-6ab8-4578-add1-1999b9057294",
      "url": "http://127.0.0.1:8000/service/posts/4ce5f723-6ab8-4578-add1-1999b9057294",
      "visibility": "PUBLIC",
      "visibleTo": [],
      "unlisted": false,
      "next": "http://127.0.0.1:8000/service/posts/682449e4-0295-418a-864c-c1f64b2a0374/comments",
      "count": 0,
      "size": 50
    }
  ],
  "next": null,
  "query": "posts",
  "size": 100,
  "previous": null
}
```

## POST /service/posts/{id}/
Checking whether the requesting author can see this FOAF post or not.

*Parameters*
  * id: The ID of the Post being requested. (required)
  * data: The input posted by the user.

Expects input in the following format:
```
{
    # The requested query. Must be set to "getPost". (required)
    "query":"getPost", 
    # The UUID of the requested Post. (required)
    "postid":"{POST_ID}", 
    # The URI of the requested Post. (required)
    "url":"http://service/posts/{POST_ID}", 
    # Information about the requesting Author. (required)
    "author":{ 
        # The URI of the requesting author. (required)
        "id":"http://127.0.0.1:5454/service/author/de305d54-75b4-431b-adb2-eb6b9e546013", 
        # The base service URL of the requesting Author's local node. (required)
        "host":"http://127.0.0.1:5454/service/", 
        # The display name of the requesting Author. (optional)
        "displayName":"Jerry Johnson", 
        # The URI of the requesting author. (required)
        "url":"http://127.0.0.1:5454/service/author/de305d54-75b4-431b-adb2-eb6b9e546013", 
        # The URI of the requesting Author's Github profile. (optional)
        "github": "http://github.com/jjohnson" 
    },
    # The URIs of the requesting Author's friends. (required; may be empty)
    "friends":[ 
        "http://127.0.0.1:5454/author/7deee0684811f22b384ccb5991b2ca7e78abacde",
        "http://127.0.0.1:5454/author/11c3783f15f7ade03430303573098f0d4d20797b",
    ]
}
```

## GET /service/posts/{id}/comments/
Returns all the comments on a given post

*Parameters* 
  * id: The id of the desired Post. (required)
  * page: The page # of the comments.
  * size: The size of the list of returned comments.
  * ordering: How to order the results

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

*Parameters*
  * id: The id of the desired Post.
  * query: The query of the comment to be posted.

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