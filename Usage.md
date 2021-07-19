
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
- package creation: `build` and `publish` packages;
- air sdk: Providing the ability to query and download the AIR SDK;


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

