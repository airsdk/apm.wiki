


## Creating a package

To create a package use the `create` command to construct a basic template:

```
apm create
```

You can specify a subdirectory to be used to keep content in a subdirectory if required:

```
apm create packageFolder
```

This will ask a few questions (package name, identifier, version etc) and will create something similar to the following structure populated with the data:

```
|____package.json
|____README.md
|____ane
|____lib
|____src
|____assets
```



### Setting properties

Open up the `package.json` file in a text editor. It's important that you set the following properties:

- `identifier`: The identifier for the package;
- `name`: The name of the package;
- `description`: A valid description of the package;
- `type`: Must be one of the supported types, `ane`, `swc` or `src`;
- `version`: SemVer version for this version of the package;
- `sourceUrl`: A url for downloading this version of the package,


The source url can be any location you specify. We suggest using github releases and adding this package zip as a release asset. The url would then be of the form:

```
https://github.com/ORGANISATION/REPOSITORY/releases/download/VERSION/IDENTIFIER_VERSION.zip
```

For example, for distriqt's Core ANE version 6.4.1: 

```
https://github.com/distriqt/ANE-Core/releases/download/v6.4.001/com.distriqt.Core_6.4.1.zip
```

This allows you to publish your packages alongside your package code.



### Dependencies

To add a dependency on another package, add a line to the `dependencies` array. The simplest way is to format a string in the format `PACKAGEIDENTIFIER:VERSION`, eg:

```json
    "dependencies": [
        "com.package.dependency.a:1.0.0" 
    ],
```

You can repeat this to add multiple dependencies:

```json
    "dependencies": [
        "com.package.dependency.a:1.0.0", 
        "com.package.dependency.b:1.2.0", 
        "com.package.dependency.c:4.0.0"
    ],
```

If you wish you can also add a dependency defined as an object:

```json
    "dependencies": [
        { 
            "id": "com.package.dependency.a", 
            "version": "1.0.0"
        }
    ],
```

both these formats are equivalent and can be mixed:


```json
    "dependencies": [
        { 
            "id": "com.package.dependency.a", 
            "version": "1.0.0"
        },
        "com.package.dependency.b:1.2.0", 
        "com.package.dependency.c:4.0.0"
    ],
```


### Configuration

If your extension requires any configuration variables (eg for manifest or info addition substitutions) you should add them to the `configuration`. This is simply an array of configuration parameter names that your extension uses and an optional "required" flag. 

These should be named exactly as you use them in the manifest/additions for correct substitution, **including case**.

```json
    "configuration": [
        "packageParam",
        "requiredParam:required",
        {
            "name": "otherRequiredParam",
            "required": "true"
        }
    ],
```



### Tags 

TODO




## Building a package

Once you have completed placing your content in the structure you can use the `build` command to construct the package zip.

```
apm build 
```

(or use the folder name if you have if in a subdirectory `apm build packageFolder`)

This will verify the content and then construct a zip file which you can publish.






## Publishing 

Firstly you must upload the zip package to your `sourceUrl` destination. Publishing will fail if this is not available.



TODO


### Publisher token



