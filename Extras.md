Optional extras that are either opt-in or opt-out when generating the project are detailed here.

## ```$ sapphire init```

![Alt Text](https://media.giphy.com/media/lT9fOcP6wusCp8l3aJ/giphy.gif)

    --no-git       don't add a git repo
By default a git repo is initialised and ready for that initial commit.
    
    --no-intro     don't add the README.txt files which explain the directories
By default there are README text files scatter throughout the app. These serve as quick reminder of the purpose of various folders and structure in Sapphire and are a nice little documentation to glance over when navigating folders on GitHub.

    --no-security  don't add security middleware
By default the [Helmet](https://www.npmjs.com/package/helmet) security offering is used to set some sane secure defaults to your api. Recommend keeping it on.

    --no-readme    don't add a README.md
Just a basic README for the front page.

    -p, --ping     add the /ping route for checking API status
Displays various information such as number of cores and memory of the server.

    -H, --heroku   add a Heroku Procfile for deploying to Heroku
The with this [Procfile](https://devcenter.heroku.com/articles/getting-started-with-nodejs#define-a-procfile) you may deploy the Sapphire project to Heroku.

    -l, --logging  add logging middleware
This some little extra custom print messages that show requests and parameters that server receives.

    -i, --inline   generate the models within model.js file instead of separate schema.json

                 WARNING: if you inline you will not be able to use Sapphire
                 update command to update models' fields and/or create relations
                 between models as well as seed them with the seed command. If
                 you inline, it is now your responsibility to maintain the model
                 schema and any relations.

Inlining will generate only model.js files with the model objects embedded within them. It is thus currently not possible to go back and modify those files to add new fields to model schema via CLI as Sapphire uses templates that overwrite files, rather than append files.

## ```$ sapphire generate```

    -a, --auth      add authorization of routes
To add authorization quickly just select this option on any model you decide to generate. The authorization offering here is JSON Web Token based [auth0](https://auth0.com/). You must have auth0 account to use this as you will need to add auth0 API information, the **DOMAIN**, **AUDIENCE**, **CLIENT_ID** and **CLIENT_SECRET** to the generated **.env** file. 

The authorisation will only be added to **create**, **update** and **delete** endpoints by default, though you may edit the routes.js file to add them to **index** and **show** as well if needed.

