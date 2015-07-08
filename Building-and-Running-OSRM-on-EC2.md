# How to use this page

The page is a supplement to the existing site on
Building OSRM [here](Building OSRM) and Running OSRM [here](Running-OSRM)

The EC2 Micro instance is running Ubuntu 12.04 LTS.

## Setting up SWAP File for compiling OSRM
It can be problematic to run the compilation process of OSRM with less than one 1GB of Ram, which is the case for EC2 Micro instances. To remedy this problem, setup a SWAP partition on the instance, with the following commands.

_sudo dd if=/dev/zero of=/swapfile bs=64M count=16<br />
sudo mkswap /swapfile<br />
sudo swapon /swapfile_

It should be possible to remove the swap file with these commands

_sudo swapoff /swapfile<br />
sudo rm /swapfile_

## How to handle OSM maps

It was enough to have a 1 GB swap file for the build. However when working with the osm.pbf file of Denmark from geofabrik, An error occurred with the message 'out of memory'. Then increase the swapfile size to 2.1GB with this command.

_sudo dd if=/dev/zero of=/swapfile bs=64M count=32_

Remember to run the remove swap command before running the command above.

It is possible to run the routing server for denmark without a swapfile, but with just below 90 MB free memory on the micro instance.

I cannot guarantee that this will not give some extra charges, with regards to the number of I/O requests.

Second problem is an error with regards to Unsupported Locale, but the following commands fixes that problem.

_sudo locale-gen en_US en_US.UTF-8<br />
sudo dpkg-reconfigure locales<br />
export LANG="en_US.UTF-8"<br />
export LC_ALL="en_US.UTF-8"_

The last problem, are correcting the names of map files in the server.ini file. And the well-known problem of the missing timestamp file, when starting the OSRM server. Here is also a quick fix for missing timestamp file.

_date +%s > denmark.osrm.timestamp_

Now you should be up and running.