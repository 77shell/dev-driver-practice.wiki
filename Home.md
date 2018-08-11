Welcome to the dev-driver-practice wiki!
Linux device driver, advanced

2018-8-10
@ Taipei

Andorid device driver

Developer registers these so call "STUB"s to HAL
@ android/sensors.cpp
@ Map to book-Advanced-1 Page-91 
---------------------------------------------------------------
	dev->con_device.open_data_source = open_data_source;
	dev->con_device.activate = activate;
	dev->con_device.set_delay = set_delay;
	dev->con_device.wake = wake;

Android HAL document
--------------------------------------------------------
Reference:
https://source.android.com/devices/architecture/hal

Key words:

HAL_MODULE_INFO_SYM
hw_module_methods_t

Check source code: android/sensor.cpp



下午：
-------------------------------------------------------------
準備 openwrt 開發環境
Follow: https://github.com/MediaTek-Labs/linkit-smart-7688-feed
	--> 執行 step1 ~ 7

$ make menuconfig

    Select the options as below:
        Target System: Ralink RT288x/RT3xxx
        Subtarget: MT7688 based boards
        Target Profile: LinkIt7688

Mtk EVB kernel source:
/home/max/src/linux-device-driver-training/ldd-training-round2/openwrt

Jollen的文件：
https://github.com/jollen/7688-embedded-linux/wiki/LED-Device-Driver

只 compile kernel，上述的步驟會 compile 整個 image
openwrt$ make target/linux/compile

-----------------------------------------------------------------
https://github.com/jollen/7688-embedded-linux/wiki/OpenWRT:-Build-Kernel

OpenWRT: Build Kernel
jollen chen edited this page 6 minutes ago · 3 revisions
Install Toolchain

$ make tools/install V=99
$ make toolchain/install V=99

Build Kernel

$ make target/linux/compile V=99


-----------------------------------------------------------------

將範例程式：/home/max/src/linux-device-driver-training/ldd-training-round2/ldd-training.jollen/cdata-openwrt
複製到開發板的 kernel source: /home/max/src/linux-device-driver-training/ldd-training-round2/openwrt/target/linux/ramips

再重新編譯 kernel : make target/linux/compile V=99
