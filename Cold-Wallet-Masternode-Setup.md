For security reasons, please made a backup of your wallet.dat before start

## QT Wallet Setup
* Synchronized your local wallet.
* Go to _XaruNodes_ section and select _My XaruNodes_ tab
* Click on _Create..._ button
* In the Alias field, write any name your XaruNode.
* In the Address field, VPS IP address : port P2P (default 23450) click OK.
* Click _Copy address_ button and Send to the address 20000 MNB exactly, and wait for 20 confirmations
* Click button “Get Config” and copy the contents.
* Create or Edit a file named XaruCoin.conf inside this folder
  * Windows: `C:\Users\<YOUR_USER>\Appdata\Roaming\XaruCoin`
  * Mac: `~/Library/Application Support/XaruCoin`
  * Linux: `~/.XaruCoin`
* Replace the rpcuser, rpcpass and port field.
* Open the port on your router/firewall
* Restart the wallet
* Unlock your wallet
* Press button _Start_ to start your XaruNode

## VPS Setup 
* Get a VPS from a provider like [DigitalOcean](https://m.do.co/c/27844ae8c478), [Vultur](https://www.vultr.com/?ref=7311163), [Amazon AWS](https://aws.amazon.com/es/), etc. 
   - Recommended VPS size at least 1gb RAM 
   - **It must be Ubuntu 16.04 (Xenial)**
* Log into your VPS and [install the XaruCoin daemon following this guide](https://github.com/xarucoin/XaruCoin/wiki/Build-Linux-Daemon)
* Wait for Synchronize it
* Stop the wallet with `./xarucoind stop`
* Edit the config with `nano ~/.XaruCoin/XaruCoin.conf` and the same config than your local wallet 
* Open the port on your router/firewall
* Start the wallet with `./xarucoind`
* Start the Masternode with `./xarucoind masternode debug` you will get _masternode started remotely_ response

* Check if you are on the QT Wallet Masternode list
