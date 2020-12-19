# COVIDA API

The COVIDA API provides a game-grouping service for you to organize your games by genre, preference, or any other way you would like!
 
The base URL of this API is /covida/

Every request and response that contain content on its body should have ```application/json``` as the media type 

Anything delimited by [] should be replaced by the respective value for the variable

Before starting to manage your groups you must first start your ElasticSearch server, which you can download [here](https://www.elastic.co/downloads/elasticsearch), and send the following request using ```cURL```:

```
PUT http://localhost:9200/groups
```
```
curl -XPUT http://localhost:9200/groups
```

## Searching for games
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
## Creating a group
```
POST /groups/create/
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
                      "id": "0" 
                      "name": "Group 1",
                      "description": "Generic description",
                      "games": []
                  }
              },
              "uri": "/covida/groups/create/0"
          }
       ```
* Common Errors:
  * 404 - Resource not Found
  * 502 - Bad Gateway

Please check the Common Error Handling section if you get one of these.



