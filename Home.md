# Welcome to the sapphire-api-generator wiki! 

# (this Wiki is currently *heavily* work in progress :) )

## Basics

Basic outline of the folder and app structure

E.g. **GET** http://localhost:3001/api/v1/users

##### Basic request-response cycle (control flow).

User -> App -> Router -> Controller -> Service -> Model -> Service -> Controller -> User

##### Basic request-response cycle (file level).

User -> server.js -> users.routes.js -> users.controller.js -> users.service.js -> users.model.js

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

Important Notes and Overview

The server, routes, controllers and models are all ‘thin’ and pretty ‘dumb’. Meaning that they do not possess any advanced or business specific logic. They simply take inputs with minimal processing and pass it to the next function/object. The work of routes, controller and models can be broken down as:

Routes:
Map API endpoints (e.g. /api/v1/users) and HTTP verbs (e.g. GET, POST, PUT, DELETE) to a controller callback.
Attach middleware to any route that needs it (e.g. add authorization middleware that checks if user is presenting a correct JSON Web Token as part of being logged in before they can create a user profile. Code below is pseudo example, not 100% the code in the app, but sufficient example nonetheless).

	const users = require("../controllers/users.controller");

app.route("/api/v1/users").post(checkJwt, users.createUser);

Controllers:
Extract the input from the request body and call appropriate service(s), passing in the values of the user query and return the result (or error, if user action is invalid) back to the user.

Models:
Define the schema and any database specific features (e.g. for MongoDB, instantiate Mongoose, define the schema, the validators, indexes and virtual methods).

Beyond the jobs described, the routes, controllers and models may not do anything else:
They may not contain any business logic, or make api calls etc, that’s the job of services.
The routes may not define the middleware inline, they must be defined in external files.
The models may not contain any business specific logic whatsoever. It’s possible to attach arbitrary functions to Mongoose schema to execute arbitrary code and indeed the ‘fat model’ paradigm seems to be pretty popular, however it’s becoming considered more and more of an anti-pattern and for a good reason, as the monolithic colossal modals are becoming more and more unmanageable. So we won't do that, because that’s the job of services.

In short, everything should be kept simple and clean.

Services:

This is where the industry seems to be heading. Companies, especially large ones such as Amazon and GitHub are moving towards service based architecture. In a nutshell, services break up your application logic into small reusable chunks. Indeed, this is an architecture that can scale indefinitely.

The services is where all the messy business logic lives. These are as ‘fat’ as needed and smart - brains of the app. They take in inputs from the controller, which ultimately came from the user. The service may then interface with the database, external APIs or even other services to get more data or persist the processed input. The service may then do more processing on results of databases, APIs, other services etc. and pass the final result back to the controller.

## Why?

The ideology behind this kind of organisation is that code reuse is maximised as routes are all similar to each other, controllers are all similar to each other and models are all similar to each other. This makes it very easy extend the app and to add the most basic RESTful resources with the option to add advanced logic if and when needed in a single location, the services. Separation of logic like this should be easier to test too.

Major advantage of why big players like Amazon and GitHub especially are moving towards this is that they have a huge array of products and large user bases. Service based architecture allows them to scale pretty much indefinitely. 

As a service is encapsulate and a black box from app point of view, it can be and do anything. Initially it makes sense for services to be defined and run on the same machine as the app itself, sharing the computing resources. However nothing stops a service from changing its internal implementation so it can connect to a totally different server written in different language to process the work. A single app can start with one machine, then evolve to connect to thousands of other machines without changing the core app code, just the service code.

It’s unlikely that we’ll reach a user base to require to have extra servers to offload some work of the services, but we’ll have the potentially nonetheless - as a neat added bonus.
