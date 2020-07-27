The first step to install Node-Core is istalling the libraries:
```
apt install -y libgoogle-perftools4 libgmp10 liburiparser1 libcurl4 gcc g++ liburiparser-dev libssl-dev libevent-dev git automake libtool make cmake libcurl4-openssl-dev libcrypto++-dev libgnutls28-dev libgcrypt20-dev libgoogle-perftools-dev g++-8 gcc-8 cpp-8 g++-8 gcc-8 gcc-8-locales g++-8-multilib gcc-8-doc gcc-8-multilib libstdc++-8-doc git curl wget

update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-8 80 --slave /usr/bin/g++ g++ /usr/bin/g++-8 --slave /usr/bin/gcov gcov /usr/bin/gcov-8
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

Please pay attention that these commands are for devices running UBUNTU 18.