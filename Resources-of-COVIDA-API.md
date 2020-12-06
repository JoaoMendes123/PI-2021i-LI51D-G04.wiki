# COVIDA API

The COVIDA API provides a game-grouping service for you to organize your games by genre, preference, or any other way you would like!
 
The base URL of this API is /covida/

Every request and response that contain content on its body should have ```application/json``` as the media type 

Anything delimited by [] should be replaced by the respective value for the variable

# Searching for games
The search resource allows you to search for games, giving as response a JSON containing up to 10 games, with their respective ID's, names and total ratings.

```
GET /games/search?[name]
```
```
curl -v localhost:8000/covida/games/search?name=[searchString]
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
    "uri": "/covida/games/search?name=example"
}
```
# Creating a group
```
POST /groups/create/[groupName]
```
```
curl -v -X POST -H "Content-Type: application/json" -d "{\"desc\": \"[description]\"}" localhost:8000/covida/groups/create/[groupName]
```
* Request
  * Body: 
    * desc - The description of the group
    * example:
        ```
         {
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
                  "message": "Group sucessfully Created.",
                  "result": {
                      "name": "Group 1",
                      "description": "Generic description",
                      "games": []
                  }
              },
              "uri": "/covida/groups/create/Group+1"
          }
       ```
* Common Errors:
  * 422 - Unprocessable Entity
  * 409 - Conflict

Please check the Common Error Handling section if you get one of these.

# Editing a Group
```
PUT /groups/edit/[groupName]
```
```
curl -v -X PUT -H "Content-Type: application/json" -d "{\"newName\": \"[newName]\",\"newDesc\":\"[newDesc]\"}" localhost:8000/covida/groups/edit/[groupName]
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
    * Body example:
         ```
            {
                "status": {
                    "message": "Group sucessfully edited.",
                    "result": {
                        "name": "Group 2",
                        "description": "Not so generic description"
                    }
                },
                "uri": "/covida/groups/edit/Group+1"
            }
         ```
  * Common Errors:
    * 422 - Unprocessable Entity
    * 404 - Not Found
    * 406 - Not Acceptable

Please check the Common Error Handling section if you get one of these.

# Listing Groups
The list groups resource lists every group present in the database, including their names, description, and the games they contain.
```
GET /groups/list
```
```
curl -v -X GET -H "Content-Type: application/json" localhost:8000/covida/groups/list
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
                "name": "Group 1",
                "description": "Not so generic description",
                "games": [
                    {
                        "id": 1,
                        "name": "Game 1",
                        "total_rating": 89.1590627164617
                    },
                    {
                        "id": 2,
                        "name": "Game 2",
                        "total_rating": 83.08639686658546
                    },
                    {
                        "id": 3,
                        "name": "Game 3",
                        "total_rating": 78.3080223324581
                    }
                ]
            },
            {
                "name": "Group 2",
                "description": "Generic description",
                "games": []
            },
            {
                "name": "Group 3",
                "description": "Generic description",
                "games": []
            }
        ]
    },
    "uri": "/covida/groups/list"
}
```
   * Common Errors
     * 404 - Not Found

# Show a group
```
GET /groups/show/[groupName]
```
```
curl -v -X GET -H "Content-Type: application/json" localhost:8000/covida/groups/show/[groupName]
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
            "name": "Group 1",
            "description": "Not so generic description",
            "games": [
                {
                    "id": 1,
                    "name": "Game 1",
                    "total_rating": 89.1590627164617
                },
                {
                    "id": 2,
                    "name": "Game 2",
                    "total_rating": 83.08639686658546
                },
                {
                    "id": 3,
                    "name": "Game 3",
                    "total_rating": 78.3080223324581
                }
            ]
        }
    },
    "uri": "/covida/groups/show/Group+1"
}
```
  * Common Errors
    * 404 - Not Found
    * 406 - Not Acceptable

Please check the Common Error Handling section if you get one of these.

# Adding a game to a group
```
POST /groups/add/[groupName]
```
```
curl -v -X POST -H "Content-Type: application/json" -d "{\"gameID\": \"[gameID]\"}" localhost:8000/covida/groups/add/[groupName]
```

* Request:
  * Body:
    * gameID - The ID of the game you wish to add to the group
    * example:
      ```
         {
            "gameID" : "2223231"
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
        "message": "Game 4 successfully added to group Group 1",
        "result": {
            "id": 4,
            "name": "Game 4",
            "total_rating": 66.82113340436895
        }
    },
    "uri": "/covida/groups/add/Group+1"
}
```
  * Common Errors:
    * 422 - Unprocessable Entity
    * 404 - Not Found
    * 406 - Not Acceptable
    * 409 - Conflict

Please check the Common Error Handling section if you get one of these.

# Removing a game from a group
```
DELETE /groups/remove/[groupName]
```
```
curl -v -X DELETE -H "Content-Type: application/json" -d "{\"gameID\": \"[gameID]\"}" localhost:8000/covida/groups/remove/[groupName]
```

* Request:
  * Body:
    * gameID - The ID of the game you wish to add to the group
    * example:
      ```
         {
            "gameID" : "2223231"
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
        "message": "Game successfully removed",
        "result": {
            "id": 4,
            "name": "Game 4",
            "total_rating": 66.82113340436895
        }
    },
    "uri": "/covida/groups/remove/Group+1"
}
```
  * Common Errors:
    * 422 - Unprocessable Entity
    * 404 - Not Found
    * 409 - Conflict
    * 406 - Not Acceptable

Please check the Common Error Handling section if you get one of these.
# Getting the games in a group sorted by rating

This resource allows you to retrieve every game in a group in a descending order of rating. It is also possible to limit the rating interval on its max and min value, to get only a partial list of games whose rating is within the interval given.

```
GET /groups/[groupName]?maxRating=[max]&minRating=[min]
```
```
curl -v -X GET -H "Content-Type: application/json" localhost:8000/covida/groups/[groupName]?minRating=[min]&maxRating=[max]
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
{
    "status": {
        "message": "Games that fit interval:",
        "result": [
            {
                "id": 1,
                "name": "Game 1",
                "total_rating": 89.1590627164617
            },
            {
                "id": 2,
                "name": "Game 2",
                "total_rating": 83.08639686658546
            }
        ]
    },
    "uri": "/covida/groups/sort/Group+1"
}
```
  * Common Errors:
    * 406 - Not Acceptable

Please check the [Common Error Handling] section if you get one of these.(https://github.com/JoaoMendes123/PI-2021i-LI51D-G04/wiki/Common-Error-Handling)