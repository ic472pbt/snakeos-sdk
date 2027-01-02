#
#	StarSemi BSP GPL source Makefile
# 	SNAKE OS source
#
# Build time:   2009/08/21
# Author:       Douglas Gazineu
#
#
CC?=arm-linux-gcc

APP_DIR=$(shell pwd)
TOOLS_DIR=$(APP_DIR)/../tools
ROOTFS_DIR=$(APP_DIR)/../rootfs
DEF_DIR=${ROOTFS_DIR}/default
TARGET_ROOT=${ROOTFS_DIR}/target
KERNELDIR=$(APP_DIR)/../kernels/linux
INSTALL_PATH?=${ROOTFS_DIR}/target
PARAM?= CC=arm-linux-gcc DESTDIR=$(TARGET_ROOT)

install: build_image to_install star_auto_install

to_install:
	# BUSYBOX
	make PREFIX=$(TARGET_ROOT) -j3 -C busybox install CROSS_COMPILE="arm-linux-"
	# E2FSPROGS
	rm ${TARGET_ROOT}/sbin/mke2fs
	cp $(APP_DIR)/e2fsprogs/misc/mke2fs ${TARGET_ROOT}/sbin
	cp $(APP_DIR)/e2fsprogs/e2fsck/e2fsck ${TARGET_ROOT}/sbin
	ln -sf mke2fs ${TARGET_ROOT}/sbin/mkfs.ext2
	ln -sf mke2fs ${TARGET_ROOT}/sbin/mkfs.ext3
	# HASERL
	cp $(APP_DIR)/haserl/src/haserl ${TARGET_ROOT}/bin
	# P910ND
	cp $(APP_DIR)/p910nd/p910nd ${TARGET_ROOT}/bin
	# INADYN
	cp $(APP_DIR)/inadyn/bin/linux/inadyn ${TARGET_ROOT}/bin
	# HD-IDLE
	#cp $(APP_DIR)/hd-idle/hd-idle ${TARGET_ROOT}/bin
	# NTPCLIENT
	cp $(APP_DIR)/ntpclient/ntpclient ${TARGET_ROOT}/bin
	# DROPBEAR
	cp $(APP_DIR)/dropbear/dropbearmulti ${TARGET_ROOT}/bin
	ln -s dropbearmulti ${TARGET_ROOT}/bin/dropbear
	ln -s dropbearmulti ${TARGET_ROOT}/bin/dropbearkey
	ln -s dropbearmulti ${TARGET_ROOT}/bin/dbclient
	ln -s dbclient ${TARGET_ROOT}/bin/ssh
	ln -s dropbearmulti ${TARGET_ROOT}/bin/scp
	# SFTP-SERVER
	cp $(APP_DIR)/openssh/sftp-server ${TARGET_ROOT}/bin
	# RSYNC
	cp $(APP_DIR)/rsync/rsync ${TARGET_ROOT}/bin
	# CURL
	cp -a $(APP_DIR)/curl/lib/.libs/libcurl.so* ${TARGET_ROOT}/lib
	# VSFTPD
	cp $(APP_DIR)/vsftpd/vsftpd ${TARGET_ROOT}/bin
	# OPKG
	# IPKG
	cp $(APP_DIR)/opkg/src/opkg-cl ${TARGET_ROOT}/bin
	# Clean up SVN
	find ${TARGET_ROOT} -name ".svn" | xargs rm -rf

build_image: to_build_image star_auto_build

to_build_image:
	# BUSYBOX
	if [ ! -e busybox/.config ] ; then cp busybox/busybox_defconfig busybox/.config; make oldconfig -C  busybox; fi
	make PREFIX=$(TARGET_ROOT) CONFIG_PREFIX=$(TARGET_ROOT) -j3 -C busybox CROSS_COMPILE="arm-linux-"

	# E2FSPROGS
	cd e2fsprogs ; \
	CC=arm-linux-gcc LD=arm-linux-ld RANLIB=arm-linux-ranlib CROSS_COMPILE=arm-linux- ./configure --host=arm-linux --build=i686-pc-linux-gnu --enable-maintainer-mode=no  --enable-verbose-makecmds=no --enable-compression=no --enable-htree --enable-profile=no --enable-checker=no --enable-jbd-debug=no --enable-blkid-debug=no --disable-testio-debug  --disable-nls --without-libintl-prefix --without-libiconv-prefix
	make -j3 -C e2fsprogs CC=arm-linux-gcc CROSS_COMPILE="arm-linux-" CFLAGS="-pipe -Os -march=armv4t"

	# INADYN
	make -j3 -C inadyn CC=arm-linux-gcc CROSS_COMPILE="arm-linux-" CFLAGS="-pipe -Os -march=armv4t"

	# HD-IDLE
	#make -j3 -C hd-idle CC=arm-linux-gcc CROSS_COMPILE="arm-linux-" CFLAGS="-pipe -Os -march=armv4t"

	# HASERL
	cd haserl ; \
	./configure \
		--prefix=$(shell pwd) --build=arm-linux-uclibc --target=arm-linux-uclibc --host=i486-linux-gnu CFLAGS="-Os -frename-registers -march=armv4t" 
	make -j3 -C haserl CROSS_COMPILE="arm-linux-"

	# P910ND
	cd p910nd ; \
	sed -ri 's,#define\t\tLOCKFILE.*,#define\t\tLOCKFILE\t\t"/var/lock-p910%cd",g' p910nd.c ; \
	sed -ri 's,#define\t\tPIDFILE.*,#define\t\tPIDFILE\t\t"/var/run-p910%cd.pid",g' p910nd.c
	make -j3 -C p910nd CROSS="arm-linux-" CONFIGDIR="/etc" BINDIR="/bin"

	# NTPCLIENT
	make -j3 -C ntpclient CROSS_COMPILE="arm-linux-"

	# DROPBEAR
	cd dropbear ; \
	CC=arm-linux-gcc LD=arm-linux-ld RANLIB=arm-linux-ranlib ./configure --host=arm-linux \
	--disable-zlib  --disable-largefile --disable-pam --disable-openpty --disable-syslog --disable-shadow --disable-lastlog --disable-utmp --disable-utmpx --disable-wtmp --disable-wtmpx --disable-loginfunc --disable-pututline --disable-pututxline --disable-harden
	make -j3 -C dropbear CC="arm-linux-gcc -std=gnu99" PROGRAMS="dropbear dropbearkey dbclient scp" MULTI=1

	# OPENSSL  (Required for curl, sftp-server)
	cd openssl ; \
	env -u CC ./Configure linux-armv4 --cross-compile-prefix=arm-linux- no-asm no-shared no-krb5 no-engine no-dso
	cd openssl ; \
	make CC="arm-linux-gcc" AR="arm-linux-ar r" RANLIB="arm-linux-ranlib" depend
	cd openssl ; \
	make CC="arm-linux-gcc" AR="arm-linux-ar r" RANLIB="arm-linux-ranlib"

	# OPENSSH  (sftp-server)
	cd openssh ; \
	./configure CC=arm-linux-gcc CPPFLAGS=-I~/include --build=arm-linux-uclibc --target=arm-linux-uclibc --host=i486-linux-gnu CFLAGS="-Os -frename-registers -march=armv4" --with-ssl-dir=../openssl --disable-etc-default-login --prefix=
	make -j3 -C openssh

	# RSYNC
	cd rsync ; \
	./configure CC=arm-linux-gcc --build=arm-linux-uclibc --target=arm-linux-uclibc --host=i486-linux-gnu CFLAGS="-Os -frename-registers -march=armv4" --disable-debug  --prefix=
	# rsync build often fails the first time
	make -j3 -C rsync || make -j3 -C rsync

	# CURL
	cd curl ;\
	./configure \
		--prefix=$(shell pwd) --build=arm-linux-uclibc --target=arm-linux-uclibc --host=i486-linux-gnu CC=arm-linux-gcc CFLAGS="-Os -frename-registers -march=armv4" \
		--without-ssl --without-gnutls --without-nss --without-libidn \
		--disable-manual --disable-verbose --disable-debug  \
		--disable-cookies --disable-dict --disable-sspi
	make -j3 -C curl CROSS_COMPILE="arm-linux-"

	# OPKG
	cd opkg ;\
	./configure CC=arm-linux-gcc --build=arm-linux-uclibc --target=arm-linux-uclibc --host=arm-linux CFLAGS="-Os -frename-registers -march=armv4" --prefix=$(shell pwd) --with-opkglibdir=/opt --enable-static --disable-shared --disable-gpg --disable-curl --disable-shave
	make -j3 -C opkg

#	# VSFTPD
	cd vsftpd ;\
	make CC=arm-linux-gcc LD=arm-linux-ld AR=arm-linux-ar RANLIB=arm-linux-ranlib CFLAGS="-pipe -Os -march=armv4t -std=gnu99"

clean: star_auto_clean
	make -C busybox clean
	make -C e2fsprogs clean
	make -C haserl clean
	make -C ntpclient clean
	make -C dropbear clean
	make -C openssl clean
	make -C curl clean
	make -C vsftpd clean
	make -C inadyn clean
	make -C opkg clean
	#make -C hd-idle clean

tags:
	find . -name *."[chS]" > filelist
	ctags -L filelist
	rm -f filelist



include star_auto.make
