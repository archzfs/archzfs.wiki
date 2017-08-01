Welcome to the archzfs wiki!

## Report an issue

To report an issue with OpenZFS integration into Arch Linux, visit the [reporting page](https://github.com/archzfs/archzfs/wiki/Reporting-an-Issue)!

## Building archzfs

### Prerequisites
1. Create a ssh-key for the aur (https://wiki.archlinux.org/index.php/Arch_User_Repository#Authentication)
2. install [clean-chroot-manager](https://aur.archlinux.org/packages/clean-chroot-manager/)<sup>aur</sup>
3. Clone this repository
```
git clone --recursive https://github.com/archzfs/archzfs.git
cd archzfs
```

### Building
To build any of the available zfs packages, you have to build the common packages first. 
```
./build.sh common update
./build.sh common make
```
You can now build modules for one of the available kernels (`std` for linux, `lts` for linux-lts and `hardened` for linux-hardened)
```
./build.sh std update
./build.sh std make
```
If everything worked, the build packages are now in `packages/<kernel>`

## Using the archzfs repository

TBD

## Contribute to the project

TBD

## Using the test scripts

TBD