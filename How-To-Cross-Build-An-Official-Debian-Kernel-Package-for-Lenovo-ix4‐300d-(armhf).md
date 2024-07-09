# Install Cross-Build Dependency

```
apt install fakeroot git kernel-wedge quilt ccache flex bison libssl-dev dh-exec rsync libelf-dev bc crossbuild-essential-armhf`
```

# Clone Git Repo of Debian Kernel

```
git clone -n https://salsa.debian.org/kernel-team/linux.git debian-kernel
cd debian-kernel
git tag -l
git checkout bookworm
```