# Prerequisites

- A Debian Bookworm machine with at least 25 GB of free space

# Install Cross-Build Dependency
```
sudo apt install fakeroot git kernel-wedge quilt ccache flex bison libssl-dev dh-exec rsync libelf-dev bc crossbuild-essential-armhf python3-jinja2 libncurses-dev
```

# Get the original kernel tarball
Check the latest kernel version for Bookworm here https://tracker.debian.org/pkg/linux

The latest kernel version is 6.1.94 as off today.
```
wget https://deb.debian.org/debian/pool/main/l/linux/linux_6.1.94.orig.tar.xz
```

# Clone Git Repo of Debian Kernel
```
git clone -n https://salsa.debian.org/kernel-team/linux.git debian-kernel
cd debian-kernel
git checkout bookworm
```

# Cross Build
Create the following script into `debian-kernel` an run it.
```
# This triplet is defined in
# https://salsa.debian.org/kernel-team/linux/tree/master/debian/config/armhf/
ARCH=armhf
FEATURESET=none
FLAVOUR=armmp-lpae

export $(dpkg-architecture -a$ARCH)
export PATH=/usr/lib/ccache:$PATH
# Build profiles is from: https://salsa.debian.org/kernel-team/linux/blob/master/debian/README.source
export DEB_BUILD_PROFILES="cross nopython nodoc pkg.linux.notools"
# Enable build in parallel
export MAKEFLAGS="-j$(($(nproc)*2))"
# Disable -dbg (debug) package is only possible when distribution="UNRELEASED" in debian/changelog
export DEBIAN_KERNEL_DISABLE_DEBUG=
[ "$(dpkg-parsechangelog --show-field Distribution)" = "UNRELEASED" ] &&
  export DEBIAN_KERNEL_DISABLE_DEBUG=yes

# Cleans up the package build directory.
# It removes any compiled binaries, temporary files, and other generated artifacts, preparing the directory for a fresh build.
fakeroot make -f debian/rules clean

# Unpack the original source archive for the package.
# It looks for the tarball (linux_X.Y.Z.orig.tar.gz) in the upper folder.
fakeroot make -f debian/rules orig

fakeroot make -f debian/rules source

# Sets up the build environment for a particular architecture, feature set, and flavour. 
fakeroot make -f debian/rules.gen setup_${ARCH}_${FEATURESET}_${FLAVOUR}

# Builds the architecture-specific binary package for the specified architecture, feature set, and flavour.
# It compiles the source code into binaries and packages them into a Debian package file.
fakeroot make -f debian/rules.gen binary-arch_${ARCH}_${FEATURESET}_${FLAVOUR}
```