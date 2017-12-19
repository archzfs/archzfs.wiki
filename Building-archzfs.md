## Prerequisites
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
# ./build.sh common-git update
# ./build.sh common-git make
```
You can now build modules for one of the available kernels
```
# ./build.sh std update
# ./build.sh std make
```
Available kernel configs:
* **std**: default linux kernel
* **lts**: linux-lts 
* **hardened**: linux-hardened 
* **zen**: linux-zen
* **vfio**: linux-vfio
* **dkms**: dkms packages

If everything worked, the build packages are now in `packages/<kernel>`