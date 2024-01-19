# Requirements
* Familiarity with the working and methodology of Unix-like systems (preferably GNU/Linux).
    * **Additionally, this guide will assume that you working on a Unix-like system.**
* A working [SailFish SDK](https://docs.sailfishos.org/Tools/Sailfish_SDK/) installation

# Build instructions
> All text contained within **Square Brackets** ([]) are placeholders.

* Create a build folder, preferably called `build.[Architecture]` (for the FairPhone 4 the `Architecture` is aarch64, so the folder would be called `build.aarch64`.)
* Change directory into the 
* The SFDK requires you to set the `target` (which is the version of SailFish you want to build for) before you are able to build packages
    > You will receive the following error when this setting is missing: `The required configuration option 'target' is not set`
    * Setting the `target` is done by executing the following command: `sfdk config target=[TargetName]`
        * As of the writing of this documentation, the used `TargetName` is `SailfishOS-4.5.0.18-aarch64`
* After setting the `target` option, can be built using the following command: `sfdk build ../`

## Full sequence of commands
```
mkdir build.aarch64
cd build.aarch64
sfdk config target="SailfishOS-4.5.0.18-aarch64"
sfdk build ../
```

## Output
The resulting `RPM` (RedHat Package Format) file will be output to the `build.[Architecture]/RPMS/`.