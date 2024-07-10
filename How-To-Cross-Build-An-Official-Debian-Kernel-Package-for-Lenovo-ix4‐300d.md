# Prerequisites

- A Debian Bookworm machine

# Install Cross-Build Dependency
```
apt install fakeroot git kernel-wedge quilt ccache flex bison libssl-dev dh-exec rsync libelf-dev bc crossbuild-essential-armhf
```
```
apt install python3-jinja2
```

# Clone Git Repo of Debian Kernel
```
git clone -n https://salsa.debian.org/kernel-team/linux.git debian-kernel
cd debian-kernel
git checkout bookworm
```

Check the latest kernel version for Bookworm here
https://tracker.debian.org/pkg/linux

The latest kernel version fo Bookworm is 6.1.94 as off today.

# Get DFSG (Debian Free Software Guidelines) of Kernel

Simple way if it already reached archive:
```
cd ..
wget https://deb.debian.org/debian/pool/main/l/linux/linux_6.1.94.orig.tar.xz
```

Cross Build
```
# This triplet is defined in
#   https://salsa.debian.org/kernel-team/linux/tree/master/debian/config/armhf/
# and its sub-directories.
ARCH=armhf
FEATURESET=armmp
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

fakeroot make -f debian/rules clean
fakeroot make -f debian/rules orig
fakeroot make -f debian/rules source
fakeroot make -f debian/rules.gen setup_${ARCH}_${FEATURESET}_${FLAVOUR}
fakeroot make -f debian/rules.gen binary-arch_${ARCH}_${FEATURESET}_${FLAVOUR}
```