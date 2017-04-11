## POST /service/internal/author/{id}/follow/
Internal endpoint used by the website's Author detail page to allow the currently logged in Author to follow another Author.
        
For local AJAX use only.

**Parameters**
 * id: The ID of the author to be followed. (UUID, required)
        
Usage on `/social/app/templates/app/author_detail.html'.

**Example Response**
```
{ 
    "followed_author": "http://site/service/author/62309fbb-72c5-4dce-bf65-4a3bf9b92f09"
}
```

## POST /service/internal/author/{id}/friendrequest/ 
Internal endpoint used by the website's Author detail page to allow the currently logged in Author to unfollow another Author.
        
For local AJAX use only.
        
Usage on `/social/app/templates/app/author_detail.html'.
        
**Parameters**
 * id: The ID of the author to be unfollowed. (UUID, required)
        
**Example Response**
```
{ 
   "unfollowed_author": "http://site/service/author/62309fbb-72c5-4dce-bf65-4a3bf9b92f09"
}
```

## POST /service/internal/author/{id}/unfollow/ 
Internal endpoint used by the website's Author detail page to allow the currently logged in Author to send a friend request to another Author.
        
If the target author is remote, it sends a request to the remote Node's `/friendrequest/` endpoint.
        
For local AJAX use only.
        
Usage on `/social/app/templates/app/author_detail.html'.
        
**Parameters**
  * id: The ID of the author to be sent a friend request. (UUID, required)
        
**Example Response**
```
{ 
    "friend_requested_author": "http://site/service/author/62309fbb-72c5-4dce-bf65-4a3bf9b92f09"
}
```