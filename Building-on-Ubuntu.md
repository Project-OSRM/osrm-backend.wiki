Note: the most common installation issue is a mismatch in Lua version Luabind was compiled against and Lua version OSRM picks up. Check Luabind's dependencies either in with apt or check `ldd /usr/lib/libluabind.so` and note the Lua version in the output. You need to install this Lua version for OSRM. For Ubuntu Trusty and later this should be Lua52.

### Ubuntu 16.04

    sudo apt-get install build-essential git cmake pkg-config \
    libbz2-dev libstxxl-dev libstxxl1v5 libxml2-dev \
    libzip-dev libboost-all-dev lua5.2 liblua5.2-0-dev libluabind-dev libtbb-dev

### Ubuntu 15.10

    sudo apt-get install build-essential git cmake pkg-config \
    libbz2-dev libstxxl-dev libstxxl1v5 libxml2-dev \
    libzip-dev libboost-all-dev lua5.2 liblua5.2-0-dev libluabind-dev libtbb-dev


### Ubuntu 15.04

    sudo apt-get install build-essential git cmake pkg-config \
    libbz2-dev libstxxl-dev libstxxl1 libxml2-dev \
    libzip-dev libboost-all-dev lua5.2 liblua5.2-0-dev libluabind-dev libtbb-dev


### Ubuntu 14.04+

    sudo apt-get install build-essential git cmake pkg-config \
    libbz2-dev libstxxl-dev libstxxl1 libxml2-dev \
    libzip-dev libboost-all-dev lua5.2 liblua5.2-0-dev libluabind-dev libtbb-dev

### Earlier Ubuntu versions

You're pretty much on your own here: you need to update CMake, your compiler and have to compile every C++ dependency locally against your new compiler yourself. It's possible for sure; if you really need to do this and need help open a ticket or ping us on IRC.