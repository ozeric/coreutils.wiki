Coreutils build notes:

* Building v8.26 on Ubuntu 16.04 (xenial) via Linux Mint 18.1 (Serena)
* Not 'debianizing' this package atm, so it'll get installed under the /usr/local/ structure for now. 

Why am I doing this ?  Just for practice ,and to keep my notes somewhere I can refer back if there are issues with the build.  I entered into software industry having taught myself on Java 1.3 from books in early 2000 and working nearly exclusively with Java for 17 years now,  just want to take a step back and become more familiar with lower level development, and I've found GNU/Linux evolution and development interesting.
Also I chucked my shiny new Windows 10 in disgust over 2 years ago and forced myself to run everything on Mint since that time.
All of this is intended for my personal environment so please don't assume anything here is safe to deploy to production servers !!  Always use a chroot or separate test machine that you don't mind getting borked.  The benefit of running v8.26 vs v7 is not terribly significant unless you've encountered some specific bug anyway -- no one will notice really , lol.

Tools:
* autoreconf v2.69
* gcc/g++ v5.4

Required Packages:
libc6 v2.23   
libacl1-dev   debian
libattr1-dev  debian
libgmp v?    (built from source)
libcap v2.25 (built from source)
openssl 1.0.2g (built from source)
groff (built from latest debian tree  v?)
groff-base ("")


Configuration Options:
--with-openssl 
--enable-no-install-program=groups,hostname,kill,uptime

I got the no-install list config option from the ArchLinux coreutils page.  Not sure why they omit those four executables, but I went ahead and did the same and will look into the reason for it soon.

* generated configure script via autoreconf -f -i
* then generated Makefile via configure using above mentioned options
* make, make install 
* N.B.  failures in make occurred due to missing cu-progs.m4 .  Looked high and low for this file and couldn't find it.   Turns out one needs to run build-aux/gen-lists-of-programs.sh to generate it.  
