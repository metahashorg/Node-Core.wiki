The first step to install Node-Core is istalling the libraries:
```
apt install gcc g++ libboost-all-dev libssl-dev git automake libtool make cmake libcurl4-openssl-dev libgoogle-perftools-dev g++-8 gcc-8 cpp-8 g++-8 gcc-8 gcc-8-locales g++-8-multilib gcc-8-doc gcc-8-multilib libstdc++-8-doc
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