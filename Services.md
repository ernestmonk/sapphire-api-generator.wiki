# Services

## Overview

This is where the industry seems to be heading. Companies, especially large ones such as Amazon and GitHub are moving towards service based architecture. In a nutshell, services break up your application logic into small reusable chunks. Indeed, this is an architecture that can scale indefinitely.

The services is where all the messy business logic lives. These are as ‘fat’ as needed and smart - brains of the app. They take in inputs from the controller, which ultimately came from the user. The service may then interface with the database, external APIs or even other services to get more data or persist the processed input. The service may then do more processing on results of databases, APIs, other services etc. and pass the final result back to the controller.