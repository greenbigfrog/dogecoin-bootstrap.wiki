1. Make sure your system is up to date: `apt update && apt upgrade`
2. Get the binary files: `wget https://github.com/dogecoin/dogecoin/releases/download/v1.10.0/dogecoin-1.10.0-linux64.tar.gz`
3. Unpack the `tar.gz`: `tar -zxvf dogecoin-1.10.0-linux64.tar.gz`
4. Launch dogecoind once (to generate folder structure etc.): `~/dogecoin-1.10.0/bin/dogecoind` (ignore the message)
5. Set a `rpcuser` and rpcpassword` in `~/.dogecoin/dogecoin.conf`:
```
echo "rpcuser=jdgjg
rpcpassword=dgskgdsk" >> ~/.dogecoin/dogecoin.conf
```
6. Download the bootstrap: `wget -O ~/.dogecoin/bootstrap.dat https://bootstrap.chain.so/bootstrap.dat`
7. Start up dogecoind: `~/dogecoin-1.10.0/bin/dogecoind`
8. Wait for dogecoind to import the bootstrap.dat and fully sync
9. You can remove the old bootstrap now: `rm ~/.dogecoin/bootstrap.dat.old`