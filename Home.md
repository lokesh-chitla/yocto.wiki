Welcome to the yocto analysis notes wiki, will be focusing on Linux OS building using Yocto framework in Ubuntu.

* **Dependencies installation :**
          " apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath socat cpio libsdl1.2-dev xterm python python3 python3-pip python3-pexpect xz-utils debianutils iputils-ping "

* **Clone Yocto project or get tarfile :**

          * " git clone -b hardknott git://git.yoctoproject.org/poky.git "
          * " wget http://downloads.yoctoproject.org/releases/yocto/yocto-3.3.3/poky-hardknott-25.0.3.tar.bz2 "

* **Build process :**

           Somehow, I'm facing issues in the yocto project clone with 'connection timeout ..'
           So, moved to other option with wget tar file option and further as-

           > tar xf  poky-hardknott-25.0.3.tar.bz2 
           > cd poky-hardknott-25.0.3
           > source oe-init-build-env mybuild
           > bitbake core-image-sato
             **_NOTE : Initially failed with error .. # #ERROR:  OE-core's config sanity checker detected a potential misconfiguration.._**
             As a work around with creating the respective file **"touch conf/sanity.conf" **able to handle for now :)
             Then, build supposed to start with command " bitbake core-image-sato "
             Once build done will see logs :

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
