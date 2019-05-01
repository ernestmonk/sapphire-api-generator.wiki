## All of the ideas here are subject to change at any time and have no fixed timeline!

## Asset description language (ADL) for generate and update commands:

The vision is to be able to intuitively describe the asset and it’s fields, in effect, describe it’s model schema via english like description language.

#### Example update (*syntax subject to change*):

```bash
$ sapphire update user has name with first and last string required warning 'Enter User name' , has birthday date , has gender string enum possible male or female or other default other , has socialId string required warning 'User must have unique social ID' unique , has createdDate date default now , has many hobby
```

#### Should output (*NOTE: this is end object that mongoose will understand, the schemas in Sapphire will be stored in JSON and loaded in when server starts, unless the models are inlined*):

```javascript
let UserSchema = new mongoose.Schema(
 {
   name: {
     first: {
       type: String,
       required: [true, "Enter User name"]
     },
     last: {
       type: String,
       required: [true, "Enter User name"]
     }
   },
   birthday: {
     type: Date
   },
   gender: {
     type: String,
     enum: ["m", "f", "o"],
     default: ["o"]
   },
   socialId: {
     type: String,
     required: [true, "User must have unique social ID"],
     unique: true
   },
   createdDate: {
     type: Date,
     default: Date.now
   },
   hobbies: [{ type: mongoose.Schema.Types.ObjectId, ref: ‘Hobby’}],
 },
 {
   getters: true
 }
);
```

### It can be as verbose or terse as you like
The aim is to promote a fluid stream of though, the following examples are all equivalent, with the exception that the default warning message is overwritten in first command:

```
$ sapphire update user has a name with first and last of type string that is required with a warning 'Enter User name' if missing , …
```
#### Should output:

```javascript
// ... rest of schema here
name: {
  first: {
    type: String,
    required: [true, "Enter User name"]
   },
    last: {
      type: String,
      required: [true, "Enter User name"]
   }
},
// ... rest of schema here
```

```
$ sapphire update user has name with first and last string required warning , …
```

#### Should output:

```javascript
// ... rest of schema here
name: {
  first: {
    type: String,
    required: [true, "user name first required"]
   },
    last: {
      type: String,
      required: [true, "user name first required"]
   }
},
// ... rest of schema here
```

## Alternative technologies support: PostgreSQL, Restify, Fastify and more.

#### Very, VERY far down into the future

Only once the core tech has been built and tested around Express Mongoose stack.

## Inter model relationship logic generation for services and tests.

Currently the inter model relationships are neither automatically generated nor automatically tested. This is all up to the api developer.

## More thorough tests

Currently tests only check for positive cases, that something saved or was returned successfully and nothing is missing. Could also add test cases to test invalid saves and expected responses when queries are invalid.

## Intelligent README.md generation

The readme could accumulate all the information about the project and produce a thorough summary.
* It could parse git and sapphire.json files to determine the app name, repository links, author(s) etc.
* It could scan the project structure and generate lists of models and API endpoint documentation.
* Presentation presets. You could have a choice of the presentation style or what should/shouldn't appear in the readme.

## JavaScript parsing over templates and conditional rendering ?!?!

The issue with templates is that they overwrite the files that's generated. If it was only possible to parse actual JavaScript source and only modify the bits needed...

No idea what's involved here. Based on limited knowledge this could be anywhere from difficult to impossible. Something strange about parsing javascript, with javascript... without running it as javascript.

## TypeScript support

Vanilla JavaScript can be a pain to debug. Types may help.

## Intelligent delete

Currently delete simply gets rid of files associated with the chosen asset. However, if there is any asset that holds references to the deleted asset, it will still have those dangling references and may cause errors. Intelligent delete would check the project and remove it's dependancies from other model schemas and services. Naturally, this step can only come after implementing inter model relationship logic as the delete step will use the same logic to alter the service file(s). 

## Update the model fields rather than overwrite

Currently Sapphire update command [replaces old field body with new one](https://github.com/ernest4/sapphire-api-generator/wiki/Commands:-sapphire-update#warning-updating-a-field-is-a-write-not-append-operation). In future, it should simply add the new property to the field body instead of overwriting it.

## GeoJSON support

Currently Sapphire has issues with GeoJSON and needs special support when using JSON backed schemas.