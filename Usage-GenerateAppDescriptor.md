
# Generate App Descriptor

> **TODO** This is still under development and these are just notes.


method for creating app descriptor including merging all the following and conflict resolution

- dependencies
- Android manifest additions
- iOS Info Additions and Entitlements
- required configuration variables to be inserted into the above



## Build Variables

Something similar to Android where build variables are placed into a configuration file. This could be the some configuration file we use to track installed packages.

https://developer.android.com/studio/build/manifest-build-variables




#### Create descriptor


```shell
apm generate app-descriptor 
```



