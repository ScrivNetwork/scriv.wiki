## NVIDIA GPUs

1. Install graphical card drivers and CUDA drivers;

1. Open terminal and run:

2. `sudo apt-get install build-essential libcurl4-openssl-dev git automake`

2. `sudo git clone https://github.com/tpruvot/ccminer.git`

2. `cd ccminer`

2. `./autogen.sh`

2. `./configure.sh`

2. `./build.sh`

1. Create a configuration file for pool mining ([pw.scriv.network](https://pw.scriv.network/) in this example):

`sudo nano scriv-pool`

Paste this command:

`./ccminer -a tribus -o stratum+tcp://45.77.95.68:8533 -u INSERT_YOUR_ADDRESS -p c=SCV`

Change `INSERT_YOUR_ADDRESS` to your SCRIV address.

To save hit "Ctrl+O" -> Hit "Ctrl+X".

`sudo chmod +x scriv-pool`

`./scriv-pool`

If everything have been configured right - mining process will be started.


1. You can track mining process at [pw.scriv.network](http://pw.scriv.network/).

***

**Solo-mining is disabled, you can mine on pool.**