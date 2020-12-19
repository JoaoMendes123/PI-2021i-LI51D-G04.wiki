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

