# ```$ sapphire update tests|asset```

## Asset Description

After a model is generated, you may update it with it's schema to reflect business logic. There are two ways to do this, directly in the **models/asset_name/asset_name.schema.json** file and/or the **update** command line interface (CLI).

## CLI

The CLI method is a nice shorthand, but currently a more limited offering compared to direct schema manipulation in schema.json which gives you full power. However with direct schema manipulation, you must remember to run 

```$ sapphire update tests asset_name``` 

to generate new [tests](https://github.com/ernest4/sapphire-api-generator/wiki/Tests) for your new schema.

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

#### WARNING: updating a field is a write, not append operation!

Currently when the field is updated, the contents are replaced with the a new body containing the update values.

Example: update the user to have a name field of type string with unique property

```
$ sapphire update user name:string unique
```

if you then go ahead and:

```
$ sapphire update user name:string required
```

Sapphire will replace the old field body with a new field body that has the **required** property only!
The only way to append an update to a field is to either modify the schema.json directly and/or write out the complete field like:

```
$ sapphire update user name:string unique required
```

#### Syntax

* There must be a space before and after a comma. e.g. **good** : ```example , text``` , **bad** : ```example,text```
* String literals must have an **inner single quoted** and an **outer double quoted** string. e.g. **good** : ```"'o'"``` , **bad** : ```"o"```
* Some properties has defaults if not specified. e.g. ```required``` will generate a generic message "asset_name must have value type_name", which can be overridden ```required:"Please provide a value"```.
* Sometimes double quotes are **optional** e.g. all of these are valid ```birthDay:date default:Date.now , anniversary:"date" default:"Date.now" ```.
* Sometimes double quotes are **mandatory** e.g. when providing string literals as previously mentioned, but also when using arrays ```books:"[string]" , gender:string enum:"['m','f','o']"```. This is because terminal treats ```[]``` in a special way and must be escaped with strings. They may also be escaped with a less readable backslashes approach e.g. ```threed:\[\[\[\]\]\]``` vs ```threed:"[[[]]]"```.
* There are extra **auth** and **createdDate** fields which are internal to Sapphire and explained in the [model](https://github.com/ernest4/sapphire-api-generator/wiki/Models#default-fields) page.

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

If you wish to have deep arbitrary nesting, you are free to edit the schema.json directly. Original intention was to have deep nesting available in CLI, but it became questionable if the idea will be of good use and it was a challenge picking suitable syntax to represent this. The one dimensional CLI interface is perfectly suitable for shallow flat field definitions, but a two dimensional JSON plane currently seems the best choice for defining deep nesting.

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

### Notes:

Currently there is no [test](https://github.com/ernest4/sapphire-api-generator/wiki/Tests) support for inter model relationships. To test inter model relationships, you'll need to write some custom tests.

Nothing special will happen with the [services](https://github.com/ernest4/sapphire-api-generator/wiki/Services#what-gets-generated) either as by default they generate some commented out boiler plate which can be used to implement inter model relationships. 

If you look at the generated JSON you'll notice that the type is an array of references, rather than a single reference. The reason for this is that with mongoose, it's possible to implement one-to-one, one-to-many and many-to-many relationships - _all_ with a **single array of references** and _all_ logic residing in a **single service**. Indeed, this is what the commented out inter model boiler plate in [services](https://github.com/ernest4/sapphire-api-generator/wiki/Services#what-gets-generated) does!