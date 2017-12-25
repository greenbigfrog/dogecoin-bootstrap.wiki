### Requirements:
* Basic understanding of the linux ecosystem
* Connect to the VPS via ssh

## VPS requirements:
* at least one core, minimum of 2 recommended
* at least 1 GB RAM, minimum of 2 GB recommended
* at least 20 GB disk

# How to set up a Dogecoin Core Full Node
1. Make sure your system is up to date: `apt update && apt upgrade`
2. Get the binary files: `wget https://github.com/dogecoin/dogecoin/releases/download/v1.10.0/dogecoin-1.10.0-linux64.tar.gz`
3. Unpack the `tar.gz`: `tar -zxvf dogecoin-1.10.0-linux64.tar.gz`
4. Launch dogecoind once (to generate folder structure etc.): `~/dogecoin-1.10.0/bin/dogecoind` (ignore the message)
5. Set a `rpcuser` and `rpcpassword` in `~/.dogecoin/dogecoin.conf`:
```
echo "rpcuser=jdgjg
rpcpassword=dgskgdsk" >> ~/.dogecoin/dogecoin.conf
```
6. Download the bootstrap: `wget -O ~/.dogecoin/bootstrap.dat https://bootstrap.chain.so/bootstrap.dat`
7. Start up dogecoind: `~/dogecoin-1.10.0/bin/dogecoind &|`
8. Wait for dogecoind to import the bootstrap.dat and fully sync. You can check the status using `~/dogecoin-1.10.0/bin/dogecoin-cli getinfo`. Compare the `blocks` number to the last block reported at [chain.so/doge](https://chain.so/doge) to see if your blockchain is fully synced
9. As soon as your wallet is fully synced you can stop dogecoind and remove the old bootstrap file: `~/dogecoin-1.10.0/bin/dogecoin-cli stop && rm ~/.dogecoin/bootstrap.dat.old`
10. Afterwards you can start dogecoind again, and you should be running a fullnode now: `~/dogecoin-1.10.0/bin/dogecoind &|`

### Tips
* To prevent dogecoind from stopping as soon as you close the ssh connection: `apt install tmux` [TL;DR](https://github.com/tldr-pages/tldr/blob/master/pages/common/tmux.md)
* To make your VPS more secure, set up a firewall: `apt install ufw` (eg. `ufw allow 22`, `ufw allow 22556`, `ufw enable`
