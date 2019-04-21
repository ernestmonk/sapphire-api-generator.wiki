# Welcome to the sapphire-api-generator wiki! 

## Basics

Basic outline of [Sapphire](https://github.com/ernest4/sapphire-api-generator/wiki/Sapphire) folder and app structure

### Example request: **GET** http://localhost:3001/api/v1/users

###### Basic request-response cycle (control flow).

**User** _->_ **App** _->_ **Router** _->_ **Controller** _->_ **[Service](https://github.com/ernest4/sapphire-api-generator/wiki#Services)** _->_ **[Model](https://github.com/ernest4/sapphire-api-generator/wiki#models)** _->_ **[Service](https://github.com/ernest4/sapphire-api-generator/wiki#Services)** _->_ **Controller** _->_ **User**

###### Basic request-response cycle (file level).

**User** -> **server.js** -> **users.routes.js** -> **users.controller.js** -> **users.service.js** -> **users.model.js**

### Steps

1. The user makes a **GET** request on the **/api/v1/users** endpoint.
2. The server gets the request and passes it to the **users route callback** attached to the /api/v1/users.
3. The users route callback executes the **users controller callback** attached to the GET method on /api/v1/users.
4. The users controller callback processes the input  and calls a **user service function** passing it any arguments it needs and awaits its result.
5. The user service function takes the input from the controller and calls the **user model function**, to persist the change to the database, passing it any arguments it needs and awaits its result.
6. The user model function takes the parameters from the user service function and executes a database action such as query or save etc. to **persist the change in the database** such as **PostgreSQL** or **MongoDB**.
7. The user model function receives the **response from the database** (success or failure) and passes it back to the user **service function**.
8. The user service function may further process the result and pass it **back to the users controller callback**.
9. The users controller callback receives the result and **sends the response back to the user**.

## Important Notes and Overview

The **server**, **routes**, **controllers** and **[models](https://github.com/ernest4/sapphire-api-generator/wiki#Models)** are all ‘_thin_’ and pretty ‘_dumb_’. Meaning that they do not possess any advanced or business specific logic. They simply take inputs with minimal processing and pass it to the next function/object.

The entire argument for [Sapphire](https://github.com/ernest4/sapphire-api-generator/wiki/Sapphire) is that the Express context can be confined to server, routes and controllers and that majority of the time, most of that web framework context is a repetitive structure that can and should be automated away so that the web developer can focus on the business specific logic that's different app to app.

This automation is essentially what the Rails and Sails frameworks aim to accomplish. The two main issues with Rails and Sails however, is that their generators follow MVC and are too rigid and opinionated. 

The issue with MVC is that there's often confusion of where to put the business logic. In the controllers (fat controllers)? Then they become difficult to test, not a popular option. In the models (fat models)? Popular approach that leads to bloated massive models.

In addition to dealing with those anti-patterns, the rigidity of those frameworks often frustrates developers who try do something beyond the norm and need to find a way to do it the Rails way.

[Sapphire](https://github.com/ernest4/sapphire-api-generator/wiki/Sapphire) aims to offer an alternative by providing an SOA (Service Oriented Architecture) based approach which will allow the user to find a place for all that business logic that is encapsulated, easily testable and extensible - the [services](https://github.com/ernest4/sapphire-api-generator/wiki#Services).

The services may be completely encapsulated and unaware that the inputs they are receiving are from Express framework, or any framework at all. The services are to be modular functions which take in inputs and produce outputs and have minimal dependancies on just the things they need to get their job done. The services can call other services and easily build up complex business logic from these modular blocks. They can perform local calculations and crunch some values, or make calls to other external APIs, it doesn't matter what they ultimately do as they are mere black boxes from callers point of view. The services should thus be easily unit testable.

This approach allows great flexibility as services can begin their life locally on the web app, but once the app becomes large enough, the service internals can be refactored to represent an interface to an entirely different web app that is hosted elsewhere and is dedicated to that one task (micro service architecture).

## Responsibilities of routes, controller, models and services:

### Routes

Map API endpoints e.g. **/api/v1/users** and HTTP verbs e.g. GET, POST, PUT, DELETE to a controller callback.
Attach middleware to any route that needs it.

e.g. add authorisation middleware that checks if user is presenting a correct JSON Web Token as part of being logged in before they can create a user profile.
_Code below is pseudo example, not 100% the code in the app, but sufficient example nonetheless_.

```javascript
const users = require("../controllers/users.controller");

app.route("/api/v1/users").post(checkJwt, users.createUser);
```

### Controllers

Extract the input from the request body and call appropriate service(s), passing in the values of the user query and return the result (or error, if user action is invalid) back to the user.

### [Models](https://github.com/ernest4/sapphire-api-generator/wiki/Models)
Define the schema and any database specific features (e.g. for MongoDB, instantiate Mongoose, define the schema, the validators, indexes and virtual methods).

Beyond the jobs described, the routes, controllers and models may not do anything else:

* They may not contain any business logic, or make api calls etc, that’s the job of **services**.
* The routes may not define the middleware inline, they must be defined in external files.
* The models may not contain any business specific logic whatsoever. It’s possible to attach arbitrary functions to Mongoose schema to execute arbitrary code and indeed the ‘fat model’ paradigm seems to be pretty popular, however it’s becoming considered more and more of an anti-pattern and for a good reason, as the monolithic colossal modals are becoming more and more unmanageable. So we won't do that, because that’s the job of **services**.

In short, everything should be kept simple and clean in the webapp framework context.

### [Services](https://github.com/ernest4/sapphire-api-generator/wiki/Services)

This is where the industry seems to be heading. Companies, especially large ones such as Amazon and GitHub are moving towards service based architecture. In a nutshell, services break up your application logic into small reusable chunks. Indeed, this is an architecture that can scale _indefinitely_.

The services is where all the messy business logic lives. These are as ‘fat’ as needed and smart - brains of the app. They take in inputs from the controller, which ultimately came from the user. The service may then interface with the database, external APIs or even other services to get more data or persist the processed input. The service may then do more processing on results of databases, APIs, other services etc. and pass the final result back to the controller.

## Why?

The ideology behind this kind of organisation is that code reuse is maximised as routes are all alike, controllers are all alike and models are all alike. This makes it very easy extend the app and to add the most basic RESTful resources with the option to add advanced logic if and when needed in a single location, the services. Separation of logic like this should be easier to test too.

Major advantage of why big players like Amazon and GitHub especially are moving towards this is that they have a huge array of products and large user bases. Service based architecture allows them to scale indefinitely. 

As a service is encapsulate and a black box from app point of view, it can be and do anything. Initially it makes sense for services to be defined and run on the same machine as the app itself, sharing the computing resources. However nothing stops a service from changing its internal implementation so it can connect to a totally different server written in different language to process the work. A single app can start with one machine, then evolve to connect to thousands of other machines without changing the core app code, just the service code.
