# Models

## Overview

In order for [Sapphire](https://github.com/ernest4/sapphire-api-generator/wiki/Sapphire) to **[update](https://github.com/ernest4/sapphire-api-generator/wiki/Commands:-sapphire-update)** the models, **seed** and **generate [tests](https://github.com/ernest4/sapphire-api-generator/wiki/Tests)**, the models are stored in **JSON** format for easy reading and writing. The user has the option to **inline** their model generation which will place the models inside the model javascript files as objects. The penalty of inlining is that user may not use [Sapphire](https://github.com/ernest4/sapphire-api-generator/wiki/Sapphire) to [update](https://github.com/ernest4/sapphire-api-generator/wiki/Commands:-sapphire-update), seed or generate tests for those models as the plain javascript cannot currently be parsed by [Sapphire](https://github.com/ernest4/sapphire-api-generator/wiki/Sapphire). 

Every attempt will be made to make the JSON model definitions match those usually seen in javascript, but it's important to know some of the slight differences that present themselves with models stored as JSON.

## Important differences of JSON backed schemas and typical Mongoose model definitions

#### In general, you must put default values in strings for [Sapphire](https://github.com/ernest4/sapphire-api-generator/wiki/Sapphire) to load them correctly.

Example mixed type, which can hold any value.
```javascript
...

"exampleMixed": { "type": "Schema.Types.Mixed", "default": "{example: { complex: 'type' } }" },

...
```

#### For JSON backed schemas, currently only field object definitions are supported!

Supported

```javascript
...

"name" : { "type" : "String" },

...
```

**NOT** supported

```javascript
...

"name" : "String",

...
```

#### For JSON backed schemas default fields, you must use quoted string!

_Note the single quotes '' inside the double quotes "" for ***example***_
```javascript
...

"name" : { "type": "String", "default" : "'example'" },

...
```

Even with enum, you must do the same as above for default. With regular Mongoose it's possible to do as follows:

```javascript
...

"name" : { "type": "String", "enum" : ["a" , "b", "c" ] "default" : ['c'] },

...
```

Currently with [Sapphire](https://github.com/ernest4/sapphire-api-generator/wiki/Sapphire) and JSON backed schemas however, you must use:

```javascript
...

"name" : { "type": "String", "enum" : ["a" , "b", "c" ] "default" : "'c'" },

...
```

### Valid JSON schema example:

```javascript
{
  "socialId": {
    "type": "String",
    "required": [true, "User must have unique social ID"],
    "unique": true
  },
  "testyMixed": { "type": "Schema.Types.Mixed" },
  "testyArray": { "type": "Array" },
  "testyMap": { "type": "Map", "of": "String" },
  "any": { "type": "[Number]" },
  "testy": { "type": "Buffer", "default": "Buffer.alloc(0)" },
  "numberHere": { "type": "Number", "default": 600 },
  "living": { "type": "Boolean", "default": true },
  "name": {
    "first": {
      "type": "String",
      "required": [true, "Enter User name"],
      "maxlength": 3
    },
    "middle": {
      "center": {
        "left": {
          "type": "String"
        },
        "right": {
          "type": "String",
          "minlength": 10
        }
      }
    },
    "last": {
      "type": "String",
      "required": [true, "Enter User name"]
    }
  },
  "gender": {
    "type": "String",
    "enum": ["m", "f", "o"],
    "default": "'o'"
  },
  "birthday": {
    "type": "Date",
    "default": "Date.now"
  },
  "createdDate": {
    "type": "Date",
    "default": "Date.now"
  },
  "auth": {
    "type": "Boolean",
    "default": true
  }
}
```

## Default fields

By default every model is created with two default fields

```javascript
{
  "createdDate": {
    "type": "Date",
    "default": "Date.now"
  },
  "auth": {
    "type": "Boolean",
    "default": false
  }
}
```

### createdDate
There is a virtual method on **asset_name.model.js** which sets the creation date of the model by default. If you don't want this, simply delete the field in she **asset_name.schema.json** and possibly the virtual method in **asset_name.model.js**

### auth
This is used by the test generator to identify which models need authorisation for integration testing and include the necessary token retrieval boiler plate in auto generated tests.