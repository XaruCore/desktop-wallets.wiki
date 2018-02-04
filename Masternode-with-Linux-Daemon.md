For security reasons, please made a backup of your wallet.dat before start

* [Install it](https://github.com/xarucoin/XaruCoin/wiki/Build-Linux-Daemon) , sync and follow this commands
* `./xarucoind masternode genkey` (Copy the response)
* `./xarucoind getaccountaddress MN` (To create a new address for the MasterNode)
* Transfer 20000 XAR to the address created on previous step and, and wait for 20 confirmations
* `./xarucoind masternode outputs`
* Stop the wallet with `./xarucoind stop`
* Edit the config with `nano ~/.XaruCoin/XaruCoin.conf` and add your parameters [like this example](https://github.com/xarucoin/XaruCoin/blob/master/examples/XaruCoin.conf)
* Open the port on your router/firewall
* Start the wallet with `./xarucoind`
* Start the masternode with `./xarucoind masternode start`
* Check if you are on the masternode list `./xarucoind masternode list pubkey`