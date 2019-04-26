Optional extras that are either opt-in or opt-out when generating the project are detailed here.

## ```$ sapphire init```

![Alt Text](https://media.giphy.com/media/lT9fOcP6wusCp8l3aJ/giphy.gif)

    --no-git       don't add a git repo
The...
    
    --no-intro     don't add the README.txt files which explain the directories
The...

    --no-security  don't add security middleware
The...

    --no-readme    don't add a README.md
The...

    --no-ping      don't add the /ping route for checking API status
The...

    -H, --heroku   add a Heroku Procfile for deploying to Heroku
The...

    -l, --logging  add logging middleware
The...

    -i, --inline   generate the models within model.js file instead of separate schema.json

                 WARNING: if you inline you will not be able to use Sapphire
                 update command to update models' fields and/or create relations
                 between models as well as seed them with the seed command. If
                 you inline, it is now your responsibility to maintain the model
                 schema and any relations.

## ```$ sapphire update```

    -a, --auth      add authorization of routes
The...

