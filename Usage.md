
# APM

The following details how to use `apm`. 

> Make sure you have installed the tool correctly first - [[Installation|Installation]]


The tool is designed to be run from the command line, so pay particular attention to adding the tool to your path.

You should be able to run `apm -v` from a command line and it will output the current version of the tool:

```shell
$ apm -v
0.0.1-alpha
```

You use the tool by passing arguments to the command. The commands often have parameters, eg:


```shell
apm search foo
```

This performs the search command looking for the keyword "foo"



## Groups 

There are several major functionality groups of the commands:

- general: informational commands such as `help` and `version`;
- project: set configuration for your AIR project and help with generation of the application descriptor (manifest additions etc);
- package: `search` and `install` packages;
- air sdk: Providing the ability to query and download the AIR SDK;
- package creation: `verify` and `upload` packages;


### General 

#### Version 

The version command outputs the version information for APM.

There are two slight variants.

The basic version outputs the version of the apm command eg

```shell
$ apm -v
0.0.1-alpha
```

The more complete command will output some additional version information

```shell
$ apm version
apm: v0.0.1-alpha
```




#### Help

The help command can be used to get information about any of the available commands.

Without any parameters the command will print a list of the availble commands:

```shell
apm help
```


You can get help about any of the commands by specifying them as a parameter to the help command:

```shell
$ apm help version
apm version

print apm version information

apm -v          print the basic apm version number
apm version     print the version information about apm
```


You can specify subcommands, for example:

```shell
$ apm help airsdk list
apm airsdk list

lists available AIR SDK versions

apm airsdk list          lists available AIR SDK versions
```



### Project  

#### Initialise 

A new project definition file can be created by using the `init` command:

```shell
apm init
```

This will run through a series of questions to setup a basic `project.apm` file.

Example:

```shell
$ apm init
✓ loaded environment
Creating new project definition file
Application Identifier [com.my.app]: com.apm.test
Application Name [My Application]: APM Test
Application Consts [1.0.0]:
```

Creates a project definition file, eg:

```json 
{
    "name": "APM Test",
    "id": "com.apm.test",
    "version": "1.0.0",
    "repositories": [],
    "configuration": {},
    "dependencies": []
}
```

#### Configuration

This command allows you to set / get parameters that are used for extensions when generating your application descriptor. 

Set: 

```shell
apm project config set <param> <value>
```

Get:

```shell
apm project config get <param>
```

- `<param>` is the name of the parameter to set/get;
- `<value>` is the new value for the parameter;


For example: 

```shell
$ apm project config set FACEBOOK_APP_ID 1234567890
```

Adds the configuration value to your `project.apm`

```json
{
    "configuration": {
        "FACEBOOK_APP_ID": "1234567890"
    },
    "name": "APM Test",
    "id": "com.apm.test",
    "version": "1.0.0",
    "dependencies": [],
    "repositories": []
}
```


#### Create descriptor

TODO 

```shell
apm generate app-descriptor 
```






### Packages


#### List installed packages

Lists the installed packages

```shell
apm list 
```




#### Search for a package

TODO

```shell
apm search starling
```


#### Install a package

TODO

```shell
apm install starling
```


#### Update installed packages

TODO

```shell
apm update 
```







### AIR SDK


There are a series of commands that will allow you to query the available AIR SDKs and to download a specific version. These commands start with `apm airsdk ...`.




#### List 

List the available AIR SDKs.

```shell
apm airsdk list
```

This command will query and list the available versions of the AIR SDK

Example:

```shell
$ apm airsdk list
✓ loaded environment
✓ Downloaded AIR SDK list
 - 33.1.1.476[2021-04-27]
 - 33.1.1.444[2021-03-25]
 - 33.1.1.406[2021-02-14]
 - 33.1.1.345[2020-12-10]
 - 33.1.1.300[2020-10-26]
 - 33.1.1.259[2020-09-15]
 - 33.1.1.217[2020-08-04]
 - 33.1.1.190[2020-07-08]
 - 33.1.1.176[2020-06-24]
 - 33.1.1.98[2020-04-07]
 - 33.1.1.86[2020-03-26]
 - 33.1.1.63[2020-03-03]
 - 33.1.1.50[2020-02-19]
 - 33.1.0.43[2020-02-12]
 - 33.1.0.37[2020-02-06]
 - 33.1.0.16[2020-01-16]
 - 33.0.2.338[2019-12-04]
 - 33.0.2.330[2019-11-26]
 - 33.0.2.315[2019-11-11]
 - 33.0.2.288[2019-10-15]
 - 33.0.2.281[2019-10-08]
 - 33.0.2.246[2019-09-03]
 - 33.0.1.228[2019-08-16]
 - 33.0.1.220[2019-08-08]
 - 33.0.0.212[2019-07-31]
 - 33.0.0.182[2019-07-01]
 - 33.0.0.175[2019-06-24]
 - 33.0.0.168[2019-06-17]
```


#### Information

Information about a specific AIR SDK version.

```shell
apm airsdk info <version>
```

- `<version>` can be one of the version codes from the `list` command (eg. `33.1.1.476`) or you can specify `latest` to query the latest version.


Example:

```shell
$ apm airsdk info latest
✓ loaded environment
✓ Retrieved AIR SDK information : 33.1.1.476
AIR SDK v33.1.1.476
  Release Date: 2021-04-27
  Release Notes:
    [Gamua-543] : Account for TextField horizontal scroll when calculating caret position
    [Gamua-754] : Ensuring an ANE can have a Mac implementation without native library
    [Gamua-758] : Updating openssl libraries to ensure they are able to load the generated cert bundle
    [Gamua-777] : Adding android.jar library path to d8 command if platformsdk is provided
    [Gamua-779] : multimedia clean-up for memory leaks when handling Video + StageVideo
    [Gamua-780] : Reverting to use android-21 platform for the NDK
    [AIR-596] : Reducing D8/DX command line length when multiple extensions are used
    [AIR-3226] : AIR SDK for MacOS to support M1 i.e. universal binaries
    [AIR-3801] : AIR Android - adding File.applicationRemovableStorageDirectory property
```



#### Install

Install a specific AIR SDK version.

```shell
apm airsdk install <version>
```

- `<version>` can be one of the version codes from the `list` command (eg. `33.1.1.476`) or you can specify `latest` to query the latest version.

This will attempt to download the specified version of the AIR SDK and install it.

> Currently this just extracts it to a directory named `AIRSDK_<VERSION>`  

Example:

```shell
$ apm airsdk install latest
✓ loaded environment
✓ Retrieved AIR SDK information : 33.1.1.476
=======================================
By downloading or using the SDK software, you hereby acknowledge that you have read HARMAN's AIR SDK developer license terms and agree to the terms therein.
https://airsdk.harman.com/assets/pdfs/HARMAN%20AIR%20SDK%20License%20Agreement.pdf
=======================================

Do you accept the terms of the license agreement? Y/n [n]: Y

Starting AIR SDK Installation
✓ AIR SDK already downloaded
✓ Extracted AIR SDK
```


