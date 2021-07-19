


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

If your extension requires any configuration variables (eg for manifest or info addition substitutions) you should add them to the `configuration`. This is simply an array of configuration parameter names that your extension uses an optional "required" flag and an optional "defaultValue". 

These should be named exactly as you use them in the manifest/additions for correct substitution, **including case**.

```json
    "configuration": [
        "packageParam",
        "requiredParam:required",
        {
            "name": "otherRequiredParam",
            "required": "true",
            "defaultValue": "A default value for the param"
        }
    ],
```

We highly recommend providing default values, this is important to facilitate easy installation of a package without requiring the user to populate configuration values. Obviously certain values will require configuration such as app identifiers, however wherever possible you should provide default values.



### Tags 

Providing tags for your package allows you to tag key features of your package, and will be used to improve the visibility of your package in the repository. You should just specify tags for the key aspects of your package to ensure it appears in appropriate search results.

You specify tags as an array of strings in the package json file, for example:

```json
"tags": [ "advertising", "app-tracking-transparency", "identifier", "idfa" ]
```



## Building a package

Building is the process of constructing a package of your content. 

Once you have completed placing your content in the structure you can use the `build` command to construct the package. 


```
apm build 
```

(or use the folder name if you have if in a subdirectory `apm build packageFolder`)

This will output the critical information from the package. verify the content and then construct a `airpackage` file which you can publish. The `airpackage` file is just a zip file but named for easy identification.


For example:

```
$ apm build idfa
Building package
- identifier:  com.distriqt.IDFA
- name:        IDFA
- description: The IDFA extension gives you simple access to the advertising identifiers on Android and iOS.
- type:        ane
- tags:        advertising,app-tracking-transparency,identifier,idfa
- version:     5.0.29
- sourceUrl:   https://github.com/distriqt/ANE-IDFA/releases/download/v5.0.029/com.distriqt.IDFA_5.0.29.airpackage
✓ Package content verified
✓ Package built: com.distriqt.IDFA_5.0.29.airpackage
```



## Publishing 

Publishing is the process of listing your package in the AIR package repository. 

In order to do this you must firstly you must upload the `airpackage` package to your `sourceUrl` destination. Publishing will fail if this is not available.

Then call `apm publish` passing the name of the package you built previously.

```shell
apm publish <your.airpackage>
```

This process will again verify the content, verify the sourceUrl is accessible, generate a checksum of the file and then check the specified dependencies are available in the repository.

Once this has been completed successfully the package will be listed in the repository.


For example:

```
$ apm publish com.distriqt.IDFA_5.0.29.airpackage
Publishing package: com.distriqt.IDFA_5.0.29.airpackage
✓ Extracted zip
- identifier:  com.distriqt.IDFA
- name:        IDFA
- description: The IDFA extension gives you simple access to the advertising identifiers on Android and iOS.
- type:        ane
- tags:        advertising,android,app-tracking-transparency,identifier,idfa,ios
- version:     5.0.29
- sourceUrl:   https://github.com/distriqt/ANE-IDFA/releases/download/v5.0.029/com.distriqt.IDFA_5.0.29.airpackage
✓ Package content verified
✓ Package definition file loaded
✓ Generated checksum: 2f3e7fd0e8a5238178f244211bf6d7ff58dfdb8e5c5df1a27f7d2561439da8db
✓ Package content verified
✓ Dependency VERIFIED: androidx.core@1.5.0
✓ Dependency VERIFIED: com.distriqt.Core@6.4.1
✓ Package published
```


### Publisher token

In order to publish to the AIR package repository you will need a publisher token. Publisher tokens are placed in your user `.apm_config` file when you call the following:


```
apm config set publisher_token XXXXXXXX
```


Currently these can only be issued directly. Please contact us if you wish to publish a package.


