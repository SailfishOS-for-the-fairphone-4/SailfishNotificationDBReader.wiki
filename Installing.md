# Installation instructions
To install the built `RPM` package on SailFishOS, the following command should be used:
```
zypper install [FullPackageFilePath]
```

`FullPackageFilePath` is the filepath or filename of the package you want to install. When the package cannot be found locally, `zypper` will try to search for it in its configured repositories.

## Installation of a local package takes very long
> This only applies when DNS timeout messages are also logged
This specific issue may be caused by the package manager first trying to reach its configured remote (network) repositories. **This issue is resolved by connecting the device to any (wireless or wired) network that is connected to the internet.**