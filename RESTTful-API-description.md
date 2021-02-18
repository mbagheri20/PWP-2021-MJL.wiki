# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

In this Chapter you must describe JUST the RESTful API, NOT THE CLIENT. Remember that client and Web API should be totally decoupled.

<h3>Chapter GOALS:</h3>
<ol>
<li> Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API will be used in the project</li>
</ol>
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 7.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 7.5 points after completing this Chapter. More detailed evaluation is provided after each heading.
</bloquote>

</details>

---

# RESTful API description
## Overview
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the Web API briefly and comment which is the main functionality that it exposes to clients. Focus in the Web API not in the application which is using this API. Take into account that in the end, a WEB API is an encapsualted functionality as well as the interface to access that functionality. This section CANNOT include a description of an application or client that uses the API.  

Justify also why you want to implement this API. Comment why a developer would like to integrate this API into their application. Try to "sell" the API to your potential customers.

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] Clients using this service may implement applications similar to [...]“</em>


Remember: The general description IS NOT just a description of the functionality. Try to market your API to potential customers.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.75 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>1.75 points in this section</strong>
<ul>
<li>The description is clearly written and explains what the API is for: <strong>0.5</strong></li>
<li>The description includes a clear justification of why this project is useful. Why do you want to build this API:</li> <strong>0.5</strong>
<li>The description describes an API - not an application or client: <strong>0.75</strong>
<ul>
<li>This means that the description is written in terms of the functionality it makes available for clients, and internal working of the API</li>
<li> <em>tip</em>: don't think about human users when writing the description - think about machines </li>
</ul>
</li>
</ul>
</bloquote>

</details>

---

:pencil2: *Write here your description*

Material Database is an API give the ability to users for managing the different structure of materials and group them in a different type of material such as two and three dimensional. Each group of structures contains data for use in computational simulation such as bonding length, position, structure type, Fermi energy, and volume. Users can use this structure to simulate the material in simulation software easily. users can add new structures with their properties. The API provides searching that supports many filters like structure type, name, and Fermi energy. material database API also provides the functionality to add a new group of structures to make novel or predicted structures in new researches. Clients can use this API to implement simulation software that uses a very complex prediction method to describe the properties of new materials.
## Main concepts and relations
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users. This section will be used in Deadline 3 to generate the list of resources. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows easily the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>1.5 points:</strong>
<ul>
<li>Concepts are named and described: <strong>0.5</strong></li>
<li>Relations among concepts is clear: <strong>0.5</strong></li>
<li>A diagram that shows relations between concepts is provided: <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: 
The projects is set in two parts. We have material part and a simulation part. For the simulation we calculate if the selected material is stable, it's total energy with it's specified attributes and add a timestamp. Material has a volume, bonding length, fermi energy and structure type characteristic. Each volume can have 2-3 different size variables depending on dimension. Structure type contains dimension and structure type as string. Fermi energy for fermi is calculated with bonding length and structure type.


We have five classes that represent the different parts of the individual material, and a class of results. The user has to login with a name and a password. There can be multiple different name and password pairs(name and password are of course one to one). Password and name would have each others id as a foreign key. The database can have multiple materials which only contain the name of the material which also works as the foreign key. Each material can have multiple "other" classes that have the materials bonding length which is a float and uses material id as a foreign key, multiple structure types that contain the name and a dimension(2D or 3D) which is a string and the material id (MC_id)as a foreign key. Each structure type and bonding length class pair has a one to one relation to fermi energy class which has material structure and material "other" as foreign keys. Each material also has a one to many relation to volume which contains 2-3 different size variables depending on the dimension of the material and it uses the material id as the foreign key. Database can also have multiple simulations and each material can have multiple simulations. Simulations are done on the specific material and its properties. Simulation has a timestamp, total energy and a boolean to tell if the result is stable. Simulations have every materials classes as foreign keys as it uses each one in the simulation.
![Entity diagram](https://github.com/mbagheri20/PWP-2021-MJL/blob/drawio/Untitled%20Diagram.svg)


## API uses
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least two clients that could use your Web API. You must explain here which is the functionality provided by the client, and how use the Web API to implement this functionality.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.75 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>1.75 points</strong>
<ul>
<li>The client descriptions are written clearly and explain what they are for: <strong>0.75</strong></li>
<li>Descriptions outline what parts of the API each client uses, and how: <strong>0.5</strong></li>
<li>At least two more examples of clients are provided (1-2 sentences per client):<strong>0.5</strong></li>
</ul>

</bloquote>

</details>

---



:pencil2: *Write here your text* Most simplistic answer is a client which is interested in showing information of the materials , and a client that is interested in using these materials. We would have human clients that add, delete and modify the materials in the database and they could also view the results of different simulations. This would be done via website and with HTTP requests in the URL or an interface which would be more pleasant to use.

A machine client would run the simulations and would contact the web API with a HTTP request. The request would contain information about which material and which attributes the machine would like to run on the simulation.


## Related work
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>2.5 points</strong> in this secton:
<ul>
<li>The selected API is similar or related to the project topic: <strong>0.5</strong></li>
<li>The API classified correctly, and is described in terms of offered functionality: <strong>1.0</strong></li>
<li>An example of a client that uses this API is provided, explaining briefly what it does: <strong>0.5</strong></li>
<li>An additional API is provided <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: Many if not all API, which revolve around food would be similar, we have list of products, and very detailed information of each product. In addition we would have some calculus that could combine the calories of delivered food or something similar. Only difference being that instead of an transaction of money or review ticket. The database instead receives a list of results for these specific food combination. For example USDA FoodData Central API is an API developed for the USDA and researchers. The API provides access to different kinds of databases relating to food nutritional values. The API is a REST API since there is no state that is saved. All communication is done via HTTP requests and every request is a signle instance where no information is saved. Two end points for the API provide searching for a food with best matches the criteria and providing details on a specific food. A client would send a GET request to /food/<fdcid> to get detailed info about a food or foods to get info on multiple foods with given FDC ID. The client could also search for food with foods/search and list them with foods/list

Other similar APIs are for example Nutritionix - Nutrition Database API and Edamam Nutrition Analysis.


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Overview |Mohammad Bagheri|2 hours|
|Main concepts and relations| Lasse Hyyryläinen | 0,5 hours|
|API uses| Lasse Hyyryläinen | 1 hours|
|Related work| Lasse Hyyryläinen | 1 hours|
|API uses |Joni Barsk| hours| 
|Related work |Joni Barsk| hours| 
|||| 
|||| 
