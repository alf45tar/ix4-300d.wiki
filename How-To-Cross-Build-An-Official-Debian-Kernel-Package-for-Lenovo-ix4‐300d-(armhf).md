# Prerequisites

- A Debian Bookworm machine

# Install Cross-Build Dependency
```
apt install fakeroot git kernel-wedge quilt ccache flex bison libssl-dev dh-exec rsync libelf-dev bc crossbuild-essential-armhf
```

# Clone Git Repo of Debian Kernel
```
git clone -n https://salsa.debian.org/kernel-team/linux.git debian-kernel
cd debian-kernel
git tag -l
```

```
git checkout bookworm
```

Check the latest kernel version for Bookworm here
https://tracker.debian.org/pkg/linux

The latest kernel version fo Bookworm is 6.1.94-1 as off today.

# Get DFSG tarball of Kernel

Simple way if it already reached archive:

wget https://deb.debian.org/debian/pool/main/l/linux/linux_6.1.94-1.orig.tar.xz