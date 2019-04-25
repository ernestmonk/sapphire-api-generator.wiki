# Commands: sapphire update

## Asset Description

After a model is generated, you may update it with it's schema to reflect business logic. There are two ways to do this, directly in the **models/asset_name/asset_name.schema.json** file and/or the **update** command line interface (CLI).

## CLI

### Example 1:

```
$ sapphire update user name:string required , age:number , gender:string enum:"['m','f','o']" default:"'o'"
```

Will generate:

```javascript
{
  "createdDate": {
    "type": "Date",
    "default": "Date.now"
  },
  "auth": {
    "type": "Boolean",
    "default": false
  },
  "name": {
    "type": "String",
    "required": [true, "name must have value string"]
  },
  "age": {
    "type": "Number"
  },
  "gender": {
    "type": "String",
    "enum": ["m", "f", "o"],
    "default": "'o'"
  }
}
```

### Notes:

#### Syntax

* There must be a space before and after a comma. e.g. **good** : ```example , text``` , **bad** : ```example,text```
* String literals must have an outer double quoted string. e.g. **good** : ```"'o'"``` , **bad** : ```"o"```
* WIP...

#### Currently, only shallow structures can be defined in CLI.

Supported, simple one level deep.

```javascript
  "nameFirst": {
    "type": "String",
    "required": [true, "nameFirst must have value string"]
  },
  "nameLast": {
    "type": "String",
    "required": [true, "nameLast must have value string"]
  },
```

**Not** supported, deep multi level nested.
```javascript
  "name": {
    "first": {
      "type": "String",
      "required": [true, "first name must have value string"]
    },
    "last": {
      "type": "String",
      "required": [true, "last name must have value string"]
    }
  }
```

If you wish to have deep arbitrary nesting, you are free to edit the schema.json directly.

### List of possible types in Sapphire:

    "String",
    "Date",
    "Number",
    "Boolean",
    "Buffer",
    "Schema.Types.Mixed",
    "mongoose.Mixed",
    "Object",
    "{}",
    "[Date]",
    "[{}]",
    "[Schema.Types.Mixed]",
    "[String]",
    "[Number]",
    "[Buffer]",
    "[Boolean]",
    "[]",
    "Array",
    "[Schema.Types.ObjectId]",
    "[mongoose.Schema.ObjectId]",
    "[[]]",
    "[[Date]]",
    "[[{}]]",
    "[[Schema.Types.Mixed]]",
    "[[String]]",
    "[[Number]]",
    "[[Buffer]]",
    "[[Boolean]]",
    "[[[]]]",
    "mongoose.Schema.ObjectId",
    "Schema.Types.ObjectId",
    "Schema.Types.Decimal128",
    "ref" // my custom type for generation purposes!

### Example 2:
You can add the relationships between models with CLI too.

```
$ sapphire update user hobbies:ref ref:hobby
```

```javascript
// ... rest of model
  },
  "hobbies": {
    "type": "[Schema.Types.ObjectId]",
    "ref": "Hobby"
  },
// ... rest of model
```

The CLI method is a nice shorthand, but currently a more limited offering compared to direct schema manipulation which gives you full access. With direct schema manipulation, you must remember to run **sapphire update tests asset_name** 