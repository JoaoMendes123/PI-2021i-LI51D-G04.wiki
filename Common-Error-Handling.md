# 404 - Not Found

If you've encountered the 404 Error, it could mean one of two things:
1.  The functionality you tried to use cannot be used yet because there is no content available on the database. Example:
          
           
If you haven't created any group but try to list groups you'll get the 404 - Not Found error together with this response:
```   
               {
                    "error": "There are no groups to be listed, create one first",
                    "uri": "/covida/groups/list"
               }
```
To resolve this issue, simply create the content you want to access, before trying to access it.

***

2.  The URL has an invalid endpoint, which could mean the functionality you're trying to use does not exist, or the group  you've tried to access does not exist.
          To resolve this issue, please set the URL according to documentation and check if you've misspelled the name of the group you're trying to access.

# 406 - Not Acceptable

The 406 Error means that no content exists for the body parameters inserted. Example:

If you have a group with games which rating spans from 70 to 90, but use the sort functionality with the rating interval from 30 to 40, you'll get this response:
```
{
    "error": "No games fit in given rating interval",
    "uri": "/covida/groups/sort/Group+1"
}
```
To resolve this issue, check the body parameters of your request.

# 422 - Unprocessable Entity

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

