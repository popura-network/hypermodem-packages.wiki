Download the SDK and packages:
```
git clone https://git.openwrt.org/openwrt/openwrt.git $HOME/SDK/openwrt
git clone https://github.com/popura-network/hypermodem-packages.git $HOME/hypermodem-packages
ln -s $HOME/hypermodem-packages/profiles $HOME/SDK/openwrt/profiles
```

Checkout to the latest stable version, i.e.:
```
cd $HOME/SDK/openwrt
git checkout v19.07.3
```

Create the feeds.conf file:
```
cp feeds.conf.default feeds.conf 
echo "src-link hypermodem $HOME/hypermodem-packages" >> feeds.conf
```

Create the pirate_builder.sh script:
```
#!/bin/bash

./scripts/feeds update -a
./scripts/feeds install -a

for conf in `ls profiles/*.config`; do
	cp $conf .config
	make defconfig
	make download
	make -j5
done

mkdir -p /tmp/images
# COPY images to /tmp/images

# rpi
for fname in `find bin/targets -name *ext4-factory.img.gz`; do
	cp $fname /tmp/images
done

# allwinner A20/A3X
for fname in `find bin/targets -name *ext4-sdcard.img.gz`; do
	cp $fname /tmp/images
done

# x86
cp bin/targets/x86/generic/openwrt-x86-generic-combined-ext4.img.gz /tmp/images

cd /tmp/images

sha256sum *.img.gz > sha256sums.txt

cat sha256sums.txt
```

Run the pirate_builder.sh script. Compiled images will be copied to the /tmp/images directory.