Welcome to the yocto analysis notes wiki, which focuses on Linux OS building using Yocto framework in Ubuntu.

* **Dependencies installation :**
          " apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath socat cpio libsdl1.2-dev xterm python python3 python3-pip python3-pexpect xz-utils debianutils iputils-ping "

* **Clone Yocto project or get tarfile :**

           * git clone -b hardknott git://git.yoctoproject.org/poky.git 
           * wget http://downloads.yoctoproject.org/releases/yocto/yocto-3.3.3/poky-hardknott-25.0.3.tar.bz2 "

* **Build process :**

           Somehow, I'm facing issues in the yocto project clone with 'connection timeout ..'
           So, moved to other option with wget tar file option and further as-

           > tar xf  poky-hardknott-25.0.3.tar.bz2 
           > cd poky-hardknott-25.0.3
           > source oe-init-build-env mybuild
           > bitbake core-image-sato
             **_NOTE : Initially failed with error .. # #ERROR:  OE-core's config sanity checker detected a potential misconfiguration.._**
             As a work around with creating the respective file **"touch conf/sanity.conf" **able to handle for now :)
             Then, build supposed to start with command and once build done will see logs :

           > touch conf/sanity.conf && bitbake core-image-sato

             ***
             ..
             python3: /usr/src/debug/python3/3.9.5-r0/Python-3.9.5/Objects/stringlib/clinic/transmogrify.h.h is owned by uid 0, 
             which is the same as the user running bitbake. This may be due to host contamination [host-user-contaminated]
             NOTE: Tasks Summary: Attempted 5920 tasks of which 0 didn't need to be rerun and 1 failed.
             Summary: 1 task failed:
                       /root/build/poky-hardknott-25.0.3/meta/recipes-devtools/perl/perl_5.32.1.bb:do_package
             Summary: There were 3070 WARNING messages shown.
             Summary: There were 4 ERROR messages shown, returning a non-zero exit code.
             #
             ***

**Minimal OS build**

            # bitbake core-image-minimal
            ..
            WARNING: linux-yocto-5.10.60+gitAUTOINC+bce2813b16_65ba2a0d84-r0 do_package_qa: QA Issue: linux-yocto: /lib/modules/5.10.60-yocto- 
            standard/kernel/net/6lowpan/nhc_fragment.ko is owned by uid 0, which is the same as the user running bitbake. 
            This may be due to host contamination [host-user-contaminated]
            NOTE: Tasks Summary: Attempted 3106 tasks of which 0 didn't need to be rerun and all succeeded.

            Summary: There were 3832 WARNING messages shown.
            # 

**Packages / components enabled list in this minimal OS is 27 as :**

            # cat min-build/tmp/deploy/images/qemux86-64/core-image-minimal-qemux86-64-20210928010026.rootfs.manifest
            base-files qemux86_64 3.0.14
            base-passwd core2_64 3.5.29
            busybox core2_64 1.33.1
            busybox-hwclock core2_64 1.33.1
            busybox-syslog core2_64 1.33.1
            busybox-udhcpc core2_64 1.33.1
            eudev core2_64 3.2.10
            init-ifupdown qemux86_64 1.0
            init-system-helpers-service core2_64 1.60
            initscripts core2_64 1.0
            initscripts-functions core2_64 1.0
            kernel-5.10.60-yocto-standard qemux86_64 5.10.60+git0+bce2813b16_65ba2a0d84
            kernel-module-uvesafb-5.10.60-yocto-standard qemux86_64 5.10.60+git0+bce2813b16_65ba2a0d84
            ldconfig core2_64 2.33
            libblkid1 core2_64 2.36.2
            libc6 core2_64 2.33
            libkmod2 core2_64 28
            libz1 core2_64 1.2.11
            modutils-initscripts core2_64 1.0
            netbase noarch 6.2
            packagegroup-core-boot qemux86_64 1.0
            sysvinit core2_64 2.99
            sysvinit-inittab qemux86_64 2.88dsf
            sysvinit-pidof core2_64 2.99
            update-alternatives-opkg core2_64 0.4.3
            update-rc.d noarch 0.8
            v86d qemux86_64 0.1.10
            #

* **Minimal OS Root FS size and start approach with logs :**

            # ls -lh min-build/tmp/deploy/images/qemux86-64/*rootfs*
            -rw-r--r-- 2 root root  14M Sep 28 06:58 min-build/tmp/deploy/images/qemux86-64/core-image-minimal-qemux86-64-20210928010026.rootfs.ext4
            -rw-r--r-- 2 root root  872 Sep 28 06:58 min-build/tmp/deploy/images/qemux86-64/core-image-minimal-qemux86-64-20210928010026.rootfs.manifest
            -rw-r--r-- 2 root root 3.2M Sep 28 06:58 min-build/tmp/deploy/images/qemux86-64/core-image-minimal-qemux86-64-20210928010026.rootfs.tar.bz2
            #

* **Full build output files and list with sizes for reference :**
            
            # ls -lh tmp/deploy/images/qemux86-64/
            total 29M
            lrwxrwxrwx 2 root root   76 Sep 28 06:57 bzImage -> bzImage--5.10.60+git0+bce2813b16_65ba2a0d84-r0-qemux86-64-20210928010026.bin
            -rw-r--r-- 2 root root 8.8M Sep 28 06:57 bzImage--5.10.60+git0+bce2813b16_65ba2a0d84-r0-qemux86-64-20210928010026.bin
            lrwxrwxrwx 2 root root   76 Sep 28 06:57 bzImage-qemux86-64.bin -> bzImage--5.10.60+git0+bce2813b16_65ba2a0d84-r0-qemux86-64-20210928010026.bin
            -rw-r--r-- 2 root root 1.4K Sep 28 06:58 core-image-minimal-qemux86-64-20210928010026.qemuboot.conf
            -rw-r--r-- 2 root root  14M Sep 28 06:58 core-image-minimal-qemux86-64-20210928010026.rootfs.ext4
            -rw-r--r-- 2 root root  872 Sep 28 06:58 core-image-minimal-qemux86-64-20210928010026.rootfs.manifest
            -rw-r--r-- 2 root root 3.2M Sep 28 06:58 core-image-minimal-qemux86-64-20210928010026.rootfs.tar.bz2
            -rw-r--r-- 2 root root 187K Sep 28 06:58 core-image-minimal-qemux86-64-20210928010026.testdata.json
            lrwxrwxrwx 2 root root   56 Sep 28 06:58 core-image-minimal-qemux86-64.ext4 -> core-image-minimal-qemux86-64-20210928010026.rootfs.ext4
            lrwxrwxrwx 2 root root   60 Sep 28 06:58 core-image-minimal-qemux86-64.manifest -> core-image-minimal-qemux86-64-20210928010026.rootfs.manifest
            lrwxrwxrwx 2 root root   58 Sep 28 06:58 core-image-minimal-qemux86-64.qemuboot.conf -> core-image-minimal-qemux86-64-20210928010026.qemuboot.conf
            lrwxrwxrwx 2 root root   59 Sep 28 06:58 core-image-minimal-qemux86-64.tar.bz2 -> core-image-minimal-qemux86-64-20210928010026.rootfs.tar.bz2
            lrwxrwxrwx 2 root root   58 Sep 28 06:58 core-image-minimal-qemux86-64.testdata.json -> core-image-minimal-qemux86-64-20210928010026.testdata.json
            -rw-r--r-- 2 root root 7.2M Sep 28 06:57 modules--5.10.60+git0+bce2813b16_65ba2a0d84-r0-qemux86-64-20210928010026.tgz
            lrwxrwxrwx 2 root root   76 Sep 28 06:57 modules-qemux86-64.tgz -> modules--5.10.60+git0+bce2813b16_65ba2a0d84-r0-qemux86-64-20210928010026.tgz

* **Build OS verify** 

            OS launch with QEMU as : " _**runqemu qemux86-64**_ "

            # During the OS running ..
            # ps aux |grep qemu
            root      974005  0.0  0.0  30844 13796 pts/0    S+   07:10   0:00 python3 /root/build/poky-hardknott-25.0.3/scripts/runqemu qemux86-64
            root      974103  8.9  0.1 3011696 509336 pts/0  Sl+  07:10   0:19 /root/build/poky-hardknott-25.0.3/build/tmp/work/x86_64-linux/qemu-helper-native/1.0-r1/recipe-sysroot-native/usr/bin/qemu-system-x86_64 -device virtio-net-pci,netdev=net0,mac=52:54:00:12:34:02 -netdev tap,id=net0,ifname=tap0,script=no,downscript=no -object rng-random,filename=/dev/urandom,id=rng0 -device virtio-rng-pci,rng=rng0 -drive file=/root/build/poky-hardknott-25.0.3/build/tmp/deploy/images/qemux86-64/core-image-minimal-qemux86-64-20210928010026.rootfs.ext4,if=virtio,format=raw -usb -device usb-tablet -cpu core2duo -m 256 -serial mon:vc -serial null -kernel /root/build/poky-hardknott-25.0.3/build/tmp/deploy/images/qemux86-64/bzImage--5.10.60+git0+bce2813b16_65ba2a0d84-r0-qemux86-64-20210928010026.bin -append root=/dev/vda rw  mem=256M ip=192.168.7.2::192.168.7.1:255.255.255.0 oprofile.timer=1
            root      989702  0.0  0.0  17672  2448 pts/2    S+   07:14   0:00 grep --color=auto qemu
            #
***
