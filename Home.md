Welcome to the Airport-Manager wiki!  
This wiki provides further information about PA165 Enterprise Java project.

## Running Airport-Manager
In folder Airport-Manager run:  `mvn clean install && mvn tomcat7:run`    
Airport-manager runs on: [`http://localhost:8082/pa165`  ](http://localhost:8082/pa165)

## Login credentials
### Role MANAGER:     
* _username_: `manager`   
* _password_: `manager`   

Manager has access to everything. Can create, update, delete all entities.

### Role CASHIER:     
* _username_: `cashier`   
* _password_: `cashier`   

Can view only Flights. Is able to create, update, delete flights with existing stewards, airplanes and airports. 

## Rest interface
Runs on: [`http://localhost:8082/pa165/rest`](http://localhost:8082/pa165/rest)

Project implements REST API for entities:
* **Steward** and methods GET, PUT, POST, DELETE
* **Airport** and methods GET, PUT, POST, DELETE
* **Flight** and method GET
* **Airplane** and method GET

| Title        | URL           | Method |  Params  | Data params (JSON) |
| ------------- |:-----------------------------------:| :-----:|:--------:| :-----:|
| Get all stewards | `/stewards/` | GET   |  |    |
| Get steward | `/stewards/id/{id}` | GET   | Steward ID |    |
| Get steward | `/stewards/name/{firstname}/{lastname}` | GET   | First name, Last name |    |
| Delete steward | `/stewards/id/{id}` | DELETE | Steward ID |    |
| Create new steward | `/stewards/create` | POST |  | {"firstName": "firstName", "lastName":"lastName", "flights":[]}   |
| Update steward | `/stewards/id/{id}` | PUT | Steward ID | {"firstName": "firstNameUpdate", "lastName":"lastNameUpdate", "flights":[]}   |


| Get team      | `/{id}` |   GET   |  Team ID  |      |
| Create new team | `/` |  POST |    |  { "id": ID_NUMBER, "name": "TEAM_NAME"}  |
| Update team | `/{id}` |  PUT |  Team ID  |  |
| Create new team | `/{id}` |  DELETE |  Team ID  |   |




## Team members
* Richard Bariny - (učo: 461431,Github name: [Richardb953](https://github.com/Richardb953)) - team leader
* Karolína Božková (učo: 422243, Github name: [Kayeeec](https://github.com/Kayeeec))
* Andrea Navrátilová - (učo: 396484,Github name: [andrea-n](https://github.com/andrea-n)) 
* Jiří Krejčí - (učo: 359640,Github name: [xkrejci7](https://github.com/xkrejci7))