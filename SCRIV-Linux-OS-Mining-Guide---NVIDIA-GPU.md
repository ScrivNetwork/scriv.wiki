# NVIDIA GPUs

Install graphical card drivers and CUDA drivers.

***

Open terminal and run:

`sudo apt-get install build-essential libcurl4-openssl-dev git automake`

`sudo git clone https://github.com/tpruvot/ccminer.git`

`cd ccminer`

`./autogen.sh`

`./configure.sh`

`./build.sh`

***

Create a configuration file for pool mining ([pw.scriv.network](https://pw.scriv.network/) in this example):

`sudo nano scriv-pool.sh`

Paste this command:

`./ccminer -a tribus -o stratum+tcp://45.77.95.68:8533 -u INSERT_YOUR_ADDRESS -p c=SCV`

Change `INSERT_YOUR_ADDRESS` to your SCRIV address.

To save hit "Ctrl+O" -> Hit "Ctrl+X".

`sudo chmod +x scriv-pool.sh`

`./scriv-pool.sh`

If everything have been configured right - mining process will be started.

***

You can track mining process at [pw.scriv.network](http://pw.scriv.network/).

***

**Solo-mining is disabled, you can mine SCRIV at pools only.**