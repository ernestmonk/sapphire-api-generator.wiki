# Models
# (this Wiki page is currently heavily work in progress :) )

## Important differences of JSON backed schemas and typical Mongoose model definitions

### In general, you must put default values in strings for Sapphire to load them correctly.

Example mixed type, which can hold any value.
```
...

"exampleMixed": { "type": "Schema.Types.Mixed", "default": "{example: { complex: 'type' } }" },

...
```

### For JSON backed schemas, currently only field object definitions are supported!

Supported

```
...

"name" : { "type" : "String" },

...
```

**NOT** supported

```
...

"name" : "String",

...
```

### For JSON backed schemas default fields, you must use quoted string!

_note the single quotes '' inside the double quotes "" for *example*_
```
...

"name" : { "type": "String", "default" : "'example'" },

...
```

Even with enum, you must use the same style for default. With regular Mongoose it's possible to do as follows:

```
...

"name" : { "type": "String", "enum" : ["a" , "b", "c" ] "default" : ['c'] },

...
```

Currently with Sapphire and JSON backed schemas however, you must use:

```
...

"name" : { "type": "String", "enum" : ["a" , "b", "c" ] "default" : "'c'" },

...
```

## Valid JSON schema example:

```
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