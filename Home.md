COVIDA
====

COVIDA is a Web Application and API that permits the creation and manipulation of groups belonging to each user, being said groups used to store videogames.
This *API* follows the principles of **REST API**, which you can read more about [here](https://searchapparchitecture.techtarget.com/definition/RESTful-API).

COVIDA API Reference
---
#### -[COVIDA Resources](https://github.com/JoaoMendes123/PI-2021i-LI51D-G04/wiki/Resources-of-COVIDA-API-v1.1)
#### -[COVIDA Common Error Handling](https://github.com/JoaoMendes123/PI-2021i-LI51D-G04/wiki/Resources-of-COVIDA-API-v1.1)

API Structure
---

### Client Structure
The Client's UI is consisted of many views, each of these views was developed using handlebars templating language, in conjuction with Bootstrap's CSS framework and its library. Using the tools formerly mentioned the following views were created, each for a specific functionality of our API:


- **login.hbs:** Displays to the user a login page where he can type his credentials(email and password), if the user doesn't have an account he can click the sign up button and get redirected to **register.hbs** view. The endpoint for this view is */users/login*
- **register.hbs:** In this view the user can input its credentials to register, after which it gets redirected to **login.hbs** view where he can login and proceed to **index.hbs**. The user can reach this endpoint via */users/register*
- **index.hbs:** This page displays a users groups where he can choose to edit, remove and show each group being displayed, the user can also search for a game, by name, in the top right corner of the screen. This view is displayed when the user is at the */site/groups* endpoint
- **groupView.hbs:** Displayed to the user if he chooses the **View** functionality present in **index.hbs**. Displayed when user is at the endpoint */site/groups/{group_id}*
- **searchView.hbs:** After searching for a game the user is redirected to this page where its displayed the various results of his search, in this view the user is also able to add a game to a group of his choosing. This view is present at the */site/games/search?name={game_name}* endpoint.


### Server Structure
The server is consisted of various modules, the main one being the **cov_server** module which permits the connection between clients and the server. The **cov_server** module, after estabilishing connectivity and receiving a request, forwards that information to one of the two main *routing* modules, **cov_web_api** or **cov_web_site**, depending on whether the request was made directly to our *API* or through connection to our website via browser. Our *API* follows the principles of **REST API**, which you can read more about [here](https://searchapparchitecture.techtarget.com/definition/RESTful-API).
The logic of our Application can be found in the **cov_services** module, whose functions are called by the *routing* modules previously explained. Said module processes the information to be sent to and retrieved from the databases and *API*'s that are used by our own *API*. Our *API* resorts to two other *API*'s:
 * **Elastic Search**:
 The Elastic Search *API* is a dynamic database which simplifies data-injection and access. Access to this *API* is made in our **cov_db** module, present in the **data** directory.
 * **IGDB**:
 The IGDB *API* is a game database developed by the famous streaming platform **Twitch**, similar to what IMDB does for movies and TV shows. Access to this *API* is made in our **igdb_data** module, also present in the **data** directory.
Besides these modules, we still have the *User* modules, whose goal is to enable user registration and authentication. The *routing* module for it is the **users_web_site**, that also resorts the **cov_services** module, which in place forwards the information to the **users_db** module, whose job is to store or get the information from the JSON file storing the users information.

How to start using this API
---

You are able to start using our API in 6 easy steps!!

1. Make sure you have downloaded the most recent release of ElasticSearch Server from [ElasticSearch Developers Website](https://www.elastic.co/downloads/elasticsearch).
2. After downloading extract the server to anywhere you like on your machine
3. If you already had it then please make sure you're using the default port of the API(9200), if you didn't have it before, this step is a freeby to you. 
4. Run **.\bin\elasticsearch.bat**
5. After waiting for elasticsearch Server to start, run **COVIDA\APP\cov_server.js** 
6. You've done it! Now just go to your favourite browser and type localhost:8000/site or simply click [here](http://localhost:8000/site)


## Previous COVIDA releases
* v1.0 - [Resources of COVIDA API](https://github.com/JoaoMendes123/PI-2021i-LI51D-G04/wiki/Resources-of-COVIDA-API-v1.0)
* v1.1 - [Resources of COVIDA API](https://github.com/JoaoMendes123/PI-2021i-LI51D-G04/wiki/Resources-of-COVIDA-API-v1.1)
## Error Handling
* v1.0 - [Common Errors Handling](https://github.com/JoaoMendes123/PI-2021i-LI51D-G04/wiki/Common-Error-Handling-v1.0)
* v1.1 - [Common Errors Handling](https://github.com/JoaoMendes123/PI-2021i-LI51D-G04/wiki/Common-Error-Handling-v1.1)

