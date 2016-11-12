**Welcome to the OH3C wiki!**

The repostitory is about the H3C 802.1x Client for OpenWrt in SYSU East Campus. The wiki consists of two parts:
* How to fast install the OH3C package.
* How to build your own OH3C and python-mini-oh3c-md5.
And here we go！

**1. Fast install**

Two installation methods available:
* (Recommend) Download the compiled package we provided and install. You can `dpkg install python` or `dpkg install python-mini` to get Python package online. To save the memory, you can try `python-mini-oh3c-md5`, which cuts off some useless Python modules. We provide [`oh3c_2016_11_12.ipk`](https://raw.githubusercontent.com/kbyran/OH3C/dl/downloads/oh3c_2016_11_12.ipk) and [`python-mini-oh3c-md5_2.6.4-4_ramips.ipk`](https://raw.githubusercontent.com/kbyran/OH3C/dl/downloads/python-mini-oh3c-md5_2.6.4-4_ramips.ipk)(ramips only). Copy them to your machine and easy install with `dpkg install foo.ipk`. 

* Directly copy files in master branch to the `/usr`. 

**2. Build your own**

[`OH3C_make.zip`](https://raw.githubusercontent.com/kbyran/OH3C/dl/downloads/OH3C_make.zip) includes build settings for OH3C and python-mini-oh3c-md5. You can compile the packages on the OpenWrt.

* Unpack `/python` into the `feeds/pakages/lang`.
* `make menuconfig` into the config menu, select `lang->python`. Choose `oh3c`, `python-mini` or `python-mini-oh3c-m5d` package according to what you need.
* `make V=99`, it would takes a while.

Feel free to share your compiled packages!