
This is a quick overview of the most common usage cases for using apm in AIR development.

**Please ensure you have [[installed|Installation]] apm first.**


## Initialise

First thing you will want to do is initialise your apm project. Make sure you are in the root of your application source, generally alongside your `src` directory, and call:

```
apm init
```

This will run through some questions about your application and then create a project.apm file in the current directory.
This is the file that will store all the information about the packages and configuration values used in your project.

```
apm init
Creating new project definition file
Application Identifier [com.my.app]: com.apm.test
Application Name [My Application]: APM Test
Application Consts [1.0.0]:
```

## Search 

Identify a package you wish to install by using `search`

```
apm search <search_query>
```

This will search the apm repository and return a list of matched packages, eg:


```
apm search advert
✓ Search complete
found [2] matching package(s) for search 'advert'
├──com.distriqt.IDFA@5.0.29   The IDFA extension gives you simple access to the advertising identifiers on Android and iOS.
└──com.distriqt.Adverts@13.2.13   Adverts (AdMob)
```



## Install

Install a package using `install`:

```
apm install <package_identifier>
```

This will install the latest version of a package and all of it's dependencies

```
apm install com.distriqt.IDFA
com.distriqt.IDFA@5.0.29
androidx.core@1.5.0
com.distriqt.Core@6.4.1
Installing package : com.distriqt.IDFA@5.0.29
✓ downloaded
✓ extracted
Installed package : com.distriqt.IDFA@5.0.29
Installing package : com.distriqt.Core@6.4.1
✓ Package already downloaded
✓ extracted
Installed package : com.distriqt.Core@6.4.1
Installing package : androidx.core@1.5.0
✓ Package already downloaded
✓ extracted
Installed package : androidx.core@1.5.0
✓ Deployed: com.distriqt.IDFA@5.0.29
✓ Deployed: com.distriqt.Core@6.4.1
✓ Deployed: androidx.core@1.5.0
```


After successfully running this command you will have a `apm_packages` directory which contains all the cached packages (this directory shouldn't be deleted but can be ignored in version control, ie. add it to your `.gitignore` file).

After installation you will have any native extensions in an `ane` directory and any `swc` in a `libs` and any source packages in a `libs_src` directory. 


For example after the above we have (ignoring the cache directory):

```
.
|____ane
| |____com.distriqt.IDFA.ane
| |____com.distriqt.Core.ane
| |____androidx.core.ane
|____project.apm
|____src
| |____Main.as
```

