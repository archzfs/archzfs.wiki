Welcome to the archzfs wiki!

## Report an issue

To report an issue with OpenZFS integration into Arch Linux, visit the [reporting page](https://github.com/archzfs/archzfs/wiki/Reporting-an-Issue)!


## Using the archzfs repository

Add the following to the end of `/etc/pacman.conf`:
```
[archzfs]
Server = http://archzfs.com/$repo/$arch
```
Both the database and the packages are signed, so you will have to add the key to pacman's trusted key list.
```
# pacman-key -r 5E1ABF240EE7A126
# pacman-key --lsign-key 5E1ABF240EE7A126
```
Then update your pacman database.
```
# pacman -Syy
```
You can now install zfs. The following package groups are available:
- archzfs-linux
- archzfs-linux-lts
- archzfs-linux-git
- archzfs-linux-lts-git

You can install multiple of these groups side by side, but you can't mix git and non git versions.

## Building archzfs

### Prerequisites
1. Create a ssh-key for the aur (https://wiki.archlinux.org/index.php/Arch_User_Repository#Authentication)
2. install [clean-chroot-manager](https://aur.archlinux.org/packages/clean-chroot-manager/)<sup>aur</sup> and pkgbuild-introspection
3. Edit `~/.config/clean-chroot-manager.conf` and set `CHROOTPATH64` to a valid path (run `ccm64` to generate a basic config file)
4. Clone this repository
```
$ git clone --recursive https://github.com/archzfs/archzfs.git
$ cd archzfs
```
4. Edit `config.sh` and update at least `makepkg_nonpriv_user`
### Building

To build any of the available zfs packages, you have to build the common packages first. 
```
# ./build.sh common update
# ./build.sh common make
```
You can now build modules for one of the available kernels (`std` for linux, `lts` for linux-lts and `hardened` for linux-hardened)
```
# ./build.sh std update
# ./build.sh std make
```
If everything worked, the build packages are now in `packages/<kernel>`

## Contribute to the project

TBD

## Using the test scripts

TBD