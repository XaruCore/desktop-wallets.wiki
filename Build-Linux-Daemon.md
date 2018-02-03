# Build linux daemon

Tested on Ubuntu 16.04

`sudo apt-get update`

`sudo apt-get upgrade`

`sudo apt-get install git build-essential libboost1.58-all-dev libssl-dev libdb5.3++-dev libminiupnpc-dev`

`git clone https://github.com/xarucoin/XaruCoin`

`cd XaruCoin/src/`

`make -f makefile.unix`