# These are the resources of COVIDA API


# Searching for games
The search functionality allows you to search for games, giving as response a JSON containing up to 10 games, with their respective ID's, names and total ratings.

```
GET /games/search
```
```
curl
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
[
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
```
# Creating a group
```
POST /groups/create/{groupName}
```
```
curl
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
             "status": "group Grupo 1 created successfully.",
             "uri": "/covida/groups/create"
          }
       ```
* Common Errors:
  * 422 - Unprocessable Entity
  * 409 - Conflict

Please check the Common Error Handling section if you get one of these.

# Editing a Group
```
PUT /groups/edit/{groupName}
```
```
curl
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
If you only wish to change one of the parameters you can do so by not including the other parameter in the body, for example, if you only                                                          
wanted to change the description this is how the body should be:

        
            {
                "newDesc" : "Not so generic description"
            }
       

* Response:
  * Success:
    * Status code: 200
    * Body example:
         ```
          Group successfully edited to
            {
               "name": "Group 2",
               "description": "Not so generic description",
               "games": []
            }
         ```
  * Common Errors:
    * 422 - Unprocessable Entity
    * 404 - Not Found
    * 406 - Not Acceptable

Please check the Common Error Handling section if you get one of these.

# Listing Groups
The list groups functionality lists every group present in the database, including their names, description, and the games they contain.
```
GET /groups/list
```
```
curl
```
* Request:
  
   No additional information is needed in the Request

* Response:
  * Success: 
    * Status code: 200
    * Body example:
```
         [
    {
        "name": "Group1",
        "description": "Generic description 1",
        "games": [
            {
                "id": 1,
                "name": "Game 1",
                "total_rating": 93.67216655864405
            },
            {
                "id": 2,
                "name": "Game 2",
                "total_rating": 89.1590627164617
            },
            {
                "id": 3,
                "name": "Game 3",
                "total_rating": 82.59174716425746
            },
            {
                "id": 4,
                "name": "Game 4",
                "total_rating": 74.9577789549123
            },
            {
                "id": 5,
                "name": "Game 5",
                "total_rating": 71.26547279707515
            }
        ]
    },
    {
        "name": "Group 2",
        "description": "Generic description 2",
        "games": []
    },
    {
        "name": "Group 3"
        "description": "Generic description 3",
        "games": []
    }
]
```
   * Common Errors
     * 404 - Not Found

# Show a group
```
GET /groups/show/{groupName}
```
```
curl
```
* Request:
  
  No additional information is needed in the Request
* Response
  * Success:
    * Status code: 200
    * Body example:
      ```
      ```
  * Common Errors
    * 404 - Not Found
    * 406 - Not Acceptable

Please check the Common Error Handling section if you get one of these.

# Adding a game to a group
```
POST /groups/add/{groupName}
```
```
curl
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
To find the ID of the game you want, please use the Search functionality previously documented.

* Response:
  * Success:
    * Status code: 200
    * Body example:
      ```
      ```
  * Common Errors:
    * 422 - Unprocessable Entity
    * 404 - Not Found
    * 406 - Not Acceptable
    * 409 - Conflict

Please check the Common Error Handling section if you get one of these.

# Removing a game from a group
```
DELETE /groups/remove/{groupName}
```
```
curl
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
To find the ID of the game you want, please use the Search functionality previously documented.

* Response:
  * Success:
    * Status code: 200
    * Body example:
      ```
      ```
  * Common Errors:
    * 422 - Unprocessable Entity
    * 404 - Not Found
    * 409 - Conflict
    * 406 - Not Acceptable

Please check the Common Error Handling section if you get one of these.
# Getting the games in a group sorted by rating

This functionality allows you to retrieve every game in a group in a descending order of rating. It is also possible to limit the rating interval on its max and min value, to get only a partial list of games whose rating is within the interval given.

```
GET /groups/sort/{groupName}
```
```
curl
```

* Request:
  * Body:
    * max - The upper limit of the rating interval
    * min - The lower limit of the rating interval
    * example:
      ```
         {
           "max" : "0",
           "min" : "100"
         }
      ```
* Response:
  * Success:
    * Status code: 200
    * Body example:
      ```
      ```
  * Common Errors:
    * 406 - Not Acceptable

Please check the Common Error Handling section if you get one of these.