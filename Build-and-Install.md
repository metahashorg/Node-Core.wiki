Please pay attention that these commands are for devices running **UBUNTU 20**.

The first step to install Node-Core is istalling the libraries:
```
sudo apt update

apt install -y libgoogle-perftools4 libgmp10 liburiparser1 libcurl4 gcc g++ liburiparser-dev libssl-dev libevent-dev git automake libtool make cmake libcurl4-openssl-dev libcrypto++-dev libgnutls28-dev libgcrypt20-dev libgoogle-perftools-dev git curl wget libboost-dev
```
After that, please, run the commands:
``` 
git clone https://github.com/metahashorg/Node-Core
cd Node-Core
mkdir build 
cd build
cmake ..
make
```
After running these commands, Node-Core could be launched.