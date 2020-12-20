# Common Error Handling

## 400 - Bad Request

The 400 Error means the request was not well formed.

To resolve this issue, please make sure your request is formed according to the documentation examples.

## 404 - Not Found

If you've encountered the 404 Error, the URL you used has an invalid endpoint, which could mean the group you've tried to access does not exist.
          To resolve this issue, please set the URL according to documentation and check if the group you're trying to access exists.

## 409 - Conflict

The 409 Error is sent when your request is valid but the server isn't able to complete the operation due to the parameters inserted. Examples:

1. Trying to remove a game that isn't present in a group. Which will get you this response:
```
{
    "error": "Couldn't find game Whirl Tour in group Group 1",
    "uri": "/covida/groups/0"
}
```
2. Trying to add a game that is already present in a group. Which will get you this response:
```
{
    "message": "Game already in group",
    "uri": "/covida/groups/5"
}
```

To resolve this issue, use the List Groups and Show Groups resource to make sure the parameters you've inserted are valid.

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

## 502 - Bad Gateway

The 502 Error means the server could not access the API or API's required to process your request. If you encounter this error please try accessing our API at a later time.

