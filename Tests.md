# Tests

## Integration testing

[Sapphire](https://github.com/ernest4/sapphire-api-generator/wiki/Sapphire) **update** command autogenerates integration tests for a chosen [model(s)](https://github.com/ernest4/sapphire-api-generator/wiki/Models). Writing tests is important, but also tedious process. The vision here is to be able to automate testing as much as possible.

The integration tests pull double duty here as both the test of the validity of the web app as well as [sapphire-api-generator](https://github.com/ernest4/sapphire-api-generator/wiki) itself. The logic is that if the generated web app runs as expected, then the generator must be running as expected too! I'm open to suggestion of a better way to test [Sapphire](https://github.com/ernest4/sapphire-api-generator/wiki/Sapphire), but till then, this will have to do.

Integration tests are split into **custom** and **generated**.

### Generated

These tests are generated after running the **update** command with [Sapphire](https://github.com/ernest4/sapphire-api-generator/wiki/Sapphire)

e.g. update tests for **one** asset.

```
$ sapphire update tests example_asset_1
```

e.g. update tests for **one or more** assets.

```
$ sapphire update tests example_asset_1 example_asset_2 example...
```

e.g. update tests for **all** assets.

```
$ sapphire update tests all
```

The generated tests are regenerated from scratch for any [model](https://github.com/ernest4/sapphire-api-generator/wiki/Models) that is selected for the update to reflect the changes in the schema of that [model](https://github.com/ernest4/sapphire-api-generator/wiki/Models). This happens regardless if the [model](https://github.com/ernest4/sapphire-api-generator/wiki/Models) has actually changed or not. It is thus important to note that **you should not write any custom tests in the generated test files as these will be wiped and overwritten every time update is run**! You may write your tests in **custom** folder instead.

Note that the test generation will not work if the [models](https://github.com/ernest4/sapphire-api-generator/wiki/Models) are **inlined**.

### Custom

These tests are generated after running the **generate** command with [Sapphire](https://github.com/ernest4/sapphire-api-generator/wiki/Sapphire) and are found in **/tests/integration/v1/custom**

```
$ sapphire generate example_asset_1
```

A minimal boilerplate is set up here, ready for you to jump in and add test cases.

## Unit testing

[Services](https://github.com/ernest4/sapphire-api-generator/wiki/Services) naturally lend themselves to unit testing as they are modular black boxes of encapsulated functionality. The user is free to write their own unit tests for services or anything else in the **tests/unit** folder.