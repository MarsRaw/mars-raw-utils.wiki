## Overview
MRU is released as a set of builds for the following targets:
* .deb for Debian/Ubuntu Linux, x64
* .rpm for Fedora/Red Hat Linux, x64
* .msi for Windows, x64
* Homebrew for MacOS

## Update Package Manifests
Update version numbers and verify calibration files and other assets that have been created since the previous release are added, as appropriate for the platform, to:
* `.rpm/mars_raw_utils.spec`
* `Cargo.toml`
* `sciimg/Cargo.toml`
* `wix/main.wxs`

## Package Builds
Binary packages are built within Docker containers to ensure a clean and controlled build environment. For Debian/Ubuntu, the latest `rust` image is used. Fedora/Red Hat is currently built on Fedora 35. Configuration (`config.sh`) and dockerfiles are located in the `docker` directory.

### Debian (apt)
The build is defined within `docker/Dockerfile.debian` and is kicked off by running:
```
sh dockerbuild-debian.sh
````
If successful, the output file will be located in `target/release/debian/`.

### Fedora (rpm)
The build is defined within `docker/Dockerfile.fedora` and is kicked off by running:
```
sh dockerbuild-fedora.sh
```
If successful, the output RPM file will be located in `target/release/rpmbuild/RPMS/x86_64/`. The output SRPM will be located in `target/release/rpmbuild/SRPMS`

### Windows
On Windows, the build is done within the standard shell or PowerShell, not within the Windows Subsystem for Linux. An installation of [Wix Toolset](https://wixtoolset.org/) is required. Unlike the Linux build, the Windows build is not performed within a Docker container.

Ensure wix is installed for cargo:
```
C:\>cargo install cargo-wix
```

Perform the build:
```
C:\>cargo wix
```

If successful, the output MSI file will be located in `target/wix/`

### Mac OS
The Homebrew formula is located in another [repo](https://github.com/kmgill/homebrew-mars-raw-utils). Releases for required for Mars Raw Utils and, if there are any changes Mars Raw Utils Data. Once a new release is published, the source tarball needs to be downloaded and their public URLs and `sha256` hash need to be updated in `Formula/Marsrawutils.rb`. 
