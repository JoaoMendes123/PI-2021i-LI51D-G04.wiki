## 400 - Bad Request

The 400 Error means the request was not well formed.

To resolve this issue, please make sure your request is formed according to the documentation examples.

## 404 - Not Found

If you've encountered the 404 Error, it could mean one of two things:
1.  The resource you tried to use cannot be used yet because there is no content available on the database. Example:
          
           
If you haven't created any group but try to list groups you'll get the 404 - Not Found error together with this response:
```   
               {
                    "error": "There are no groups to be listed, create one first",
                    "uri": "/covida/groups/list"
               }
```
To resolve this issue, simply create the content you want to access, before trying to access it.

***

2.  The URL has an invalid endpoint, which could mean the resource you're trying to use does not exist, or the group  you've tried to access does not exist.
          To resolve this issue, please set the URL according to documentation and check if you've misspelled the id of the group you're trying to access.

## 422 - Unprocessable Entity

If you get the 422 Error, it means there is a spelling error in your body parameters. Example:

Let's say you're trying to remove a game from a group and this is your body:

```
{
"gamID" : "4"
}
```
you will get the 422 Error together with the response:
```
Invalid body syntax - cannot find gameID - please make sure body params are according to the documentation.
```

The server is not able to process the parameter "gamID" because the correct semantic is "gameID". To resolve this issue check the spelling on your request's body.

