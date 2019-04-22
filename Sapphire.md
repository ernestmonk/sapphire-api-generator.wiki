# Sapphire

## Yet another framework?

I know what you're thinking. I agree that the exponential proliferation of web frameworks, fuelled by the rise of Javascript has made lives of web developers arguably harder than they were before due to the endless chase of the next hot thing. This is sadly ironic as the frameworks, of course, aim to make dev life _easier_ and provide a one stop shop for everything.

In my opinion, the front end framework battle is arguably over and the dust has settled with React as the winner. React, in my opinion, is the winner because it's least opinionated and most modular. 

The back end is still up for grabs however. The field appears to be largely split between do-it-all Rails/Sails and do do-one-thing Express, Restify, Fastify etc. Sapphire comes in to strike a balance between leaving everything up the imagination with Express and forcing you into a certain mould with Rails.

With Sapphire, the vision is that you _can_ generate an entire back end through CLI with minimal amount of custom code like Rails. You should be able to bootstrap an entire project and configurations with a single command. You should be able to define models and autogenerate the express context, with minimum necessary service logic along with integration tests with a single command.

With Sapphire, the vision is that you _don't have to_ do any of that either. Instead of generating project with default options, you may opt in or opt out of various extras that you may / may not want. Instead of defining models as JSON you may choose to generate them inline within javascript and take if from there editing them in your IDE. If you do that you won't be able to take advantage of Sapphire's seeding and test generation, but you'll still benefit from the auto generation of routes, controllers, models and services boilerplate. 

With Sapphire, the vision is that you're given a structure, which you may build upon and deviate from as you wish.

The 1.0 release is not the final vision, but it's a step towards it!

## Dependancies

Node.js package explosion is another issue. I'm a huge fan of **not** reinventing the wheel and using what is available. However, when it comes to Node and Sapphire, it was a conscious deliberate effort to minimise external dependancies. Anything reasonably small, I tried to build myself, rather than importing a small little package that will itself will import a million other small little packages and I would appreciate if any contributors would do the same!

The exceptions are of course the main dependancies like Express, Commander, Mongoose etc. and any reasonably large, well established and stable packages that will solve a lot of problems and ideally will have small footprint.