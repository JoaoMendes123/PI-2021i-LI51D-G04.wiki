# COVIDA API

The COVIDA API provides a game-grouping service for you to organize your games by genre, preference, or any other way you would like!
 
The base URL of this API is /covida/

Every request and response that contain content on its body should have ```application/json``` as the media type 

Anything delimited by [] should be replaced by the respective value for the variable

## Searching for games
The search resource allows you to search for games, giving as response a JSON containing up to 10 games, with their respective ID's, names and total ratings.

```
GET /games/?[name]
```
```
curl -v localhost:8000/covida/games/?name=[searchString]
```
* Request:
  * Body: none
  * Query: 
    * name - String that you wish to search for

* Response:
  * Success:
    * Status code: 200
    * body example:
```
{
    "status": {
        "message": "Displaying search results",
        "result": [
            {
                "id": 1,
                "name": "Game 1",
                "total_rating": 93.6699433421581
            },
            {
                "id": 2,
                "name": "Game 2",
                "total_rating": 85.52172591511655
            },
            {
                "id": 3,
                "name": "Game 3",
                "total_rating": 99.11115655788021
            },
            {
                "id": 4,
                "name": "Game 4"
            },
            {
                "id": 5,
                "name": "Game 5",
                "total_rating": 64.97107212663785
            },
            {
                "id": 6,
                "name": "Game 6"
            },
            {
                "id": 7,
                "name": "Game 7",
                "total_rating": 72.15005401121425
            },
            {
                "id": 8,
                "name": "Game 8",
                "total_rating": 82.3334560088026
            }
        ]
    },
    "uri": "/covida/games/?name=example"
}
```
* Common Errors:
    * 422 - Unprocessable Entity

Please check the [Common Error Handling](https://github.com/JoaoMendes123/PI-2021i-LI51D-G04/wiki/Common-Error-Handling) section if you get one of these.
## Creating a group
```
POST /groups/
```
```
curl -XPOST -H "Content-Type: application/json" -d "{\"name\":\"[groupName]\",\"desc\": \"[description]\"}" localhost:8000/covida/groups/
```
* Request
  * Body: 
    * name - Name of the Group
    * desc - The description of the group
    * example:
        ```
         {
             "name" : "Generic name"
             "desc" : "Generic description"
         }
        ```
* Response:
  * Success
    * Status code: 201
    * Body: 
       ```
          {
              "status": {
                  "message": "Group successfully Created.",
                  "result": {
                      "id": 0
                      "name": "Group 1",
                      "description": "Generic description",
                      "games": []
                  }
              },
              "uri": "/covida/groups/"
          }
       ```
## Editing a Group
```
PUT /groups/[groupID]
```
```
curl -XPUT -H "Content-Type: application/json" -d "{\"newName\": \"[newName]\",\"newDesc\":\"[newDesc]\"}" localhost:8000/covida/groups/[groupID]
```
* Request
  * Body:
    * newName - The new name you wish to give the group
    * newDesc - The new description you wish to give the group
    * example:
      ```
         {
             "newName" : "Group 2",
             "newDesc" : "Not so generic description"
         }
      ```
If you only wish to change one of the parameters you can do so by not including the other parameter in the body, for example, if you only wanted to change the description this is how the body should be:

        
            {
                "newDesc" : "Not so generic description"
            }
       

* Response:
  * Success:
    * Status code: 200
        * Group edited:
            * Body example:
                 ```
                    {
                        "status": {
                            "message": "Group sucessfully edited.",
                            "result": {
                                "id": "0",
                                "name": "Group 2",
                                "description": "Not so generic description"
                            }
                        },
                        "uri": "/covida/groups/0"
                    }
                 ```
        * Group not modified:
            * Body example: 
                ```
                    {
                        "status": {
                            "message": "Group was not modified",
                            "result": {
                                "id": "0",
                                "name": "Group 1",
                                "description": "Generic description"
                            }
                        },
                        "uri": "/covida/groups/0"
                    }
                ```
  * Common Errors:
    * 422 - Unprocessable Entity
    * 404 - Not Found

Please check the [Common Error Handling](https://github.com/JoaoMendes123/PI-2021i-LI51D-G04/wiki/Common-Error-Handling) section if you get one of these.

## Listing Groups
The list groups resource lists every group present in the database, including their names, description, and the games they contain.
```
GET /groups
```
```
curl -X GET -H "Content-Type: application/json" localhost:8000/covida/groups
```
* Request:
   No additional information is needed in the Request

* Response:
  * Success: 
    * Status code: 200
    * Body example:
```
{
    "status": {
        "message": "Listing all groups",
        "result": [
            {
                "id": 0
                "name": "Group 1",
                "description": "Not so generic description",
            },
            {
                "id": 1
                "name": "Group 2",
                "description": "Generic description",
            },
            {
                "id": 2
                "name": "Group 3",
                "description": "Generic description",
            }
        ]
    },
    "uri": "/covida/groups/"
}
```

## Show a group
```
GET /groups/[groupID]
```
```
curl -XGET -H "Content-Type: application/json" localhost:8000/covida/groups/[groupID]
```
* Request:
  
  No additional information is needed in the Request
* Response
  * Success:
    * Status code: 200
    * Body example:
```
{
    "status": {
        "message": "Displaying group Group 1",
        "result": {
            "id": "0"
            "name": "Group 1",
            "description": "Not so generic description",
            "games": [
                {
                    "id": 1,
                    "name": "Game 1"
                },
                {
                    "id": 2,
                    "name": "Game 2"
                },
                {
                    "id": 3,
                    "name": "Game 3"
                }
            ]
        }
    },
    "uri": "/covida/groups/show/0"
}
```
  * Common Errors
    * 404 - Not Found

Please check the [Common Error Handling](https://github.com/JoaoMendes123/PI-2021i-LI51D-G04/wiki/Common-Error-Handling) section if you get one of these.

## Adding a game to a group
```
POST /groups/[groupID]
```
```
curl -XPOST -H "Content-Type: application/json" -d "{\"gameID\": \"[gameID]\"}" localhost:8000/covida/groups/[groupID]
```

* Request:
  * Body:
    * gameID - The ID of the game you wish to add to the group
    * example:
      ```
         {
            "gameID" : "18"
         }
      ```
To find the ID of the game you want, please use the Search resource previously documented.

* Response:
  * Success:
    * Status code: 200
    * Body example:
```
{
    "status": {
        "message": "Game Max Payne successfully added to group Grupo",
        "result": {
            "id": "6",
            "name": "Grupo",
            "description": "Generic description",
            "games": [
                {
                    "name": "Fallout 3",
                    "id": 15
                },
                {
                    "name": "Max Payne",
                    "id": 18
                }
            ]
        }
    },
    "uri": "/covida/groups/6"
}
```
  * Common Errors:
    * 422 - Unprocessable Entity
    * 404 - Not Found
    * 409 - Conflict

Please check the [Common Error Handling](https://github.com/JoaoMendes123/PI-2021i-LI51D-G04/wiki/Common-Error-Handling) section if you get one of these.

## Removing a game from a group
```
DELETE /groups/[groupID]
```
```
curl -XDELETE -H "Content-Type: application/json" -d "{\"gameID\": \"[gameID]\"}" localhost:8000/covida/groups/[groupID]
```

* Request:
  * Body:
    * gameID - The ID of the game you wish to add to the group
    * example:
      ```
         {
            "gameID" : "18"
         }
      ```
To find the ID of the game you want, please use the Search resource previously documented.

* Response:
  * Success:
    * Status code: 200
    * Body example:
```
{
    "status": {
        "message": "Game Max Payne successfully removed from group Grupo",
        "result": {
            "id": "6",
            "name": "Grupo",
            "description": "Generic description",
            "games": [
                {
                    "name": "Fallout 3",
                    "id": 15
                }
            ]
        }
    },
    "uri": "/covida/groups/6"
}

```
  * Common Errors:
    * 422 - Unprocessable Entity
    * 404 - Not Found
    * 409 - Conflict

Please check the [Common Error Handling](https://github.com/JoaoMendes123/PI-2021i-LI51D-G04/wiki/Common-Error-Handling) section if you get one of these.

## Getting the games in a group sorted by rating

This resource allows you to retrieve every game in a group in a descending order of rating. It is also possible to limit the rating interval on its max and min value, to get only a partial list of games whose rating is within the interval given.
Not assigning a value to *minRating* or *maxRating* on the query string will result in the variables assuming default values(100 for *maxRating* and 0 for *minRating*).

```
GET /groups/[groupID]?maxRating=[max]&minRating=[min]
```
```
curl -XGET -H "Content-Type: application/json" "localhost:8000/covida/groups/[groupID]?minRating=[min]&maxRating=[max]"
```

* Request:
  * Body: none
  * Query
    * maxRating - The upper limit of your rating interval
    * minRating - The lower limit of your rating interval
* Response:
  * Success:
    * Status code: 200
    * Body example:
```
"status": {
        "message": "Games that fit interval:",
        "result": {
            "id": "6",
            "name": "Grupo",
            "description": "Generic description",
            "games": [
                {
                    "id": 20,
                    "name": "BioShock",
                    "total_rating": 90.1986481197709
                },
                {
                    "id": 41,
                    "name": "Deus Ex",
                    "total_rating": 89.87129441360389
                },
                {
                    "id": 15,
                    "name": "Fallout 3",
                    "total_rating": 86.7161351845961
                },
                {
                    "id": 18,
                    "name": "Max Payne",
                    "total_rating": 80.2829995252248
                },
                {
                    "id": 17,
                    "name": "Fallout Tactics: Brotherhood Of Steel",
                    "total_rating": 70.3986872030814
                }
            ]
        }
    },
    "uri": "/covida/groups/6?maxRating=95&minRating=50"
}
```
  * Common Errors:
    * 404 - Not Found

Please check the [Common Error Handling](https://github.com/JoaoMendes123/PI-2021i-LI51D-G04/wiki/Common-Error-Handling) section if you get one of these.

## Deleting a group

```
GET /groups/[groupID]
```
```
curl -XGET -H "Content-Type: application/json" "localhost:8000/covida/groups/[groupID]"
```

* Request:

  No additional information is needed in the request.
  
* Response:
  * Success:
    * Status code: 200
    * Body example:
```
{
    "status": {
        "message": "Group Grupo deleted",
        "result": {
            "id": "6",
            "name": "Grupo",
            "description": "Generic description",
            "games": [
                {
                    "name": "Fallout 3",
                    "id": 15
                },
                {
                    "name": "Fallout Tactics: Brotherhood Of Steel",
                    "id": 17
                },
                {
                    "name": "BioShock",
                    "id": 20
                },
                {
                    "name": "Deus Ex",
                    "id": 41
                }
            ]
        }
    },
    "uri": "/covida/groups/6"
}
```
  * Common Errors:
    * 404 - Not Found

Please check the [Common Error Handling](https://github.com/JoaoMendes123/PI-2021i-LI51D-G04/wiki/Common-Error-Handling) section if you get one of these.





