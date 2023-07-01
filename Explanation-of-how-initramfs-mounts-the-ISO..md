## Explanation of how initramfs mounts the ISO.

### ISO structure
- Assume the structure of the ISO file will be like this:
```
- boot/ vmlinuz, initramfs
- isolinux/ <isolinux stuff, hybrid, etc.>
- EFI/ <grub EFI stuff>
- fs/rootfs # can be erofs or squashfs
```

- The initramfs: 
Ensure the initramfs has these directories: 
```
- /dev/
- /proc/
- /sys/
- /run/
- /new_root/
- <other directories contain binaries, libraries and necessary configuration files>
```

### Generating initramfs
> I am not gonna be specific for any initramfs generator. You are on your own.

- `busybox` binaries since it supports a wide range of necessary commands. 
- Some binaries from `util-linux`, namely `losetup`, `switch_root`.
- `kmod` binaries are needed. 
- A shell such as `mksh` is required because `ash` sometimes does not work properly.
- All the libraries for the binaries (use `ldd` to trace them). 
- Modules (take a look at base.sh and basefs.sh of [Hanh Linux gen-initramfs hooks][2])
- All modules information files at `/lib/modules/<kernel version>` 
- An `init` file lies at the root of the initramfs.
- If the initramfs generator supports hooks, add several hooks to support the ISO process below.
- Otherwise, modify the `init` file to do that.

### Process
This section explains how the initramfs should work in an installation disc.

#### Step 1: The bootloader (isolinux or GRUB) loads the kernel and initramfs.

#### Step 2: The initramfs mounts some necessary filesystem (`devtmpfs`, `proc`, `sysfs`, `tmpfs`).

#### Step 3: The initramfs parses the command line (`/proc/cmdline`)

In this step, we should provide some variables that can be used later:

- `isolabel=<label>`: ISO label. This allows the creator to change the ISO label easily (for example, different releases) without modifying the hook/init file to mount itself.

- `copytoram=<bool>`: Enable copy to ram (extracting the `rootfs` file to `tmpfs`).

These variables are not parsed by default. ISO creators must do this manually.

#### Step 4: The initramfs inserts modules if requested.

Here, the creator should tell the initramfs to load various modules which are required for mounting the ISO file before triggering `udevd` to make the ISO accessible. For example:
```
modprobe overlay iso9660 squashfs loop #erofs and other necessary modules
```

Prepare some necessary directories for mounting ISO and `rootfs` and setting up `overlayfs`. 
```
# ISO 
mkdir -p /run/iso/ 

# rootfs
mkdir -p /run/fs/sys

# other dirs for overlayfs
mkdir -p /run/fs/write
mkdir -p /run/fs/work
```

#### Step 5: The initramfs triggers `udevd`

Not every modules can be inserted successfully. We just need the ISO block device accessible first.

#### Step 6: The initramfs mounts the root filesystem. 

There are two ways to mount the ISO `rootfs`:

1. Using `udev` with root device changed to `/dev/disk/by-label/<symlink to ISO>`

This is not usable on `eudev`, probably due to the lack of support for this in `eudev`.

2. Using `blkid` with modification. 

It is a bit trickier compared to the first solution, since it requires more steps to find the ISO. 

If you are using an initramfs generator which uses a function (mount handler) to mount filesystem (for example, `mkinitcpio`), we should (or must (?)) replace it with our prepared one to mount the ISO. The ISO mount handler for `overlayfs` is different from the one for normal filesystem (like `ext4`).

The second way will be explained.

1. Add a `Press any key to continue`. This is required since the ISO will not be found if we do not have this step. The ISO may need a break to mount successfully, though `sleep` do not work for this.
> I don't know why it has to be like this either, will try to explain it. 

```
echo "Press any key to continue"
read a
```

2. Check for the existence and validity of the ISO.

```
# LABEL is parsed above (isolabel) or in the init file. 
iso=$(blkid | grep $LABEL | cut -d ":" -f 1)

if test -z "$iso"; then
  echo "Failed to find the ISO. This should be fixed before going to next step"
  /bin/sh
fi

# Avoid having more than one ISO is selected, which can trigger an error.
iso="$(echo $iso | cut -d " " -f 1)"

# Check if the ISO is a block device (?) 
if test -L "$iso"; then 
  iso="$(readlink $iso)"
fi

if ! test -b "$iso"; then
   echo "ISO is not a block device."
   /bin/sh
fi

```

3. Mount the ISO, set up a loop device for `rootfs` and then mount it.

```
mount -t iso9660 -o ro $iso /run/iso

# Get the next available loop device name
loopdev=$(losetup -f)
losetup $loopdev /run/iso/fs/rootfs

# If filesystem type is erofs, change fstype to erofs
# Throw a shell if mounting encounters an error.
mount -t $fstype -o ro $loopdev /run/fs/sys/ || /bin/sh
```

4. Mount the final filesystem to new root directory

```
# Some initramfs genereator such as mkinitcpio or hanh-linux/gen-initramfs requires
# root variable (or something similar) not to be empty before mounting.
export root=$loopdev

# If the initramfs has a default mount handler, replaces it.
# For example:
export mount_handle=mount_iso
mount_iso() {
  # ${1} is /new_root
  mount -t overlay overlay -o upperdir=/run/fs/write,lowerdir=/run/fs/sys,workdir=/run/fs/work ${1} || /bin/sh
}

# Else, simply like this: 
# mount -t overlay overlay -o upperdir=/run/fs/write,lowerdir=/run/fs/sys,workdir=/run/fs/work /new_root || /bin/sh

```

#### Step 7: The initramfs checks for rootfs (mountpoint at `/new_root`) `/sbin/init`, cleans the memory and then moves to the new root by using `switch_root`

[2]: https://github.com/hanh-linux/gen-initramfs/tree/main/hooks