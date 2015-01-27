## Full planet timings

On the [Demo Server](https://github.com/DennisOSRM/Project-OSRM/wiki/Demo-server), the timings were as follows on 2/27/2013:

* osrm-extract 3h10
* osrm-prepare 4h50
* Plus a little overhead from copying / compiling / restarting

So **just over 8h total**.

At the moment of writing, at least 55GB of free RAM are necessary to complete the entire tool-chain.

## Other timings

Processing [North-America](http://download.geofabrik.de/north-america.html) on an [m2.4xlarge](http://aws.amazon.com/ec2/instance-types/) EC2 instance:
* osrm-extract 2h15
* osrm-prepare 4h10

Using 8 cores (defined in `extractor.ini` and `contractor.ini` and the following .stxxl:  `disk=/osm/stxxl,40000,syscall`

### User-Contributed Story

_Note that this only describes a successful extraction run. The graph preparing step failed for lack of RAM._

High-Memory Quadruple Extra Large Instance **68.4 GB of memory**, **26 EC2 Compute Units** (**8 virtual cores with 3.25 EC2 Compute Units each**), 1690 GB of local instance storage, 64-bit platform

Instance was started at 1:35 PM (and it finished at 4:20 PM). I allocated 400 GB of disk space to stxxl(Just because I don't want to take any risk with low allocation, though it took about 120GB out of it till my process was alive, unfortunately it didn't went too far.) 

The extraction process took about **2 hours and 45 minutes** to complete and generated two files **planet.osrm** and **planet.osrm.restrictions** which were 16GB (**15644 MB** to be more precise) and 2 MB respectively. During this whole extraction process the **memory usage peak** was 23% approximately and the cpu usage varied from 60% to 110%. After the complete extraction the disk space. 

Following is the output of extraction process showing time so that you may get an idea how much time it takes.

```
        Parse Data Thread Finished
 	[extractor] parsing finished after 2968.81 seconds
	[extractor] Sorting used nodes        ... ok, after 87.5432s
	[extractor] Erasing duplicate nodes   ... ok, after 95.8619s
	[extractor] Sorting all nodes         ... ok, after 2061.31s
	[extractor] Sorting used ways         ... ok, after 24.7719s
	[extractor] Sorting restrctns. by from... ok, after 24.8801s
	[extractor] Fixing restriction starts ... ok, after 45.958s
	[extractor] Sorting restrctns. by to  ... ok, after 0.16124s
	[extractor] Fixing restriction ends   ... ok, after 22.0372s
	[info extractor.cpp:312] usable restrictions: 112352
	[extractor] Confirming/Writing used nodes     ... ok, after 716.915s
	[extractor] setting number of nodes   ... ok
	[extractor] Sorting edges by start    ... ok, after 803.349s
	[extractor] Setting start coords      ... ok, after 958.393s
	[extractor] Sorting edges by target   ... ok, after 790.56s	
	[extractor] Setting target coords     ... ok, after 1348.08s
	[extractor] setting number of edges   ... ok
	[extractor] writing street name index ... ok, after 0.856781s
	[info extractor.cpp:500] Processed 37298 nodes/sec and 39263.5 edges/sec
	[info extractor.cpp:504] [extractor] finished.
```

### Preparation Step :
This step is more cpu and memory intensive. osrm-prepare was started at about 4:23 PM and right after starting it, it continously took 100% CPU and the **memory consumption** increased from 22% to as high as 79% (which means about 50 GB on this server.) 

At this point i.e after about 15 minutes from the start of the osrm-prepare, it was killed (core dumped) and prompt showed :

           terminate called after throwing an instance of 'std::bad_alloc'
           what():  std::bad_alloc
           Aborted (core dumped)

This error occurs when the machine runs out of RAM.

## Summary :

* The stxxl file was about 120 GB used till the end of the process, so you can set this file size somewhere around it ( Make it 150 GB, if you have enough space to be out of risk).
* While the OSRM extraction process was not so much memory and cpu intensive ( Peak of memory- 22.5% i.e about 15GB of RAM, Peak of CPU usage - 110%, but the CPU usage average was around 80%. This while a maximum CPU usage of 800% was possible.)
* Time it took to extract the whole planet was approximately 3 hours on the above mentioned server 

### User-Contributed Story №2
All workload with planet.pbf (from 12.04.2014) was succesfully completed on my home Apple iMac 27" under Ubuntu via Virtualbox (Core i5, 32 Gb RAM, 2x960 Gb Crucial M500 SSD's in RAID0 via LaCie Little Big Disk Thunderbolt)

My poor 4-core CPU at 2.9 GHz was compensated by huge Linux swap of 900 Gb on fast SSD's

```
sudo fallocate -l 900G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

([Full article here](https://www.digitalocean.com/community/articles/how-to-add-swap-on-ubuntu-14-04))

My .stxxl
   disk=/tmp/stxxl,200000,syscall

osrm-extract output the follow:

```
osm@OSRM:~$ cd OSRM
osm@OSRM:~/OSRM$ cd build
osm@OSRM:~/OSRM/build$ ./osrm-extract /home/osm/world.pbf
[info] Input file: world.pbf
[info] Profile: profile.lua
[info] Threads: 8
[info] Using script profile.lua
[STXXL-MSG] STXXL v1.3.1 (release)
[STXXL-MSG] 1 disks are allocated, total space: 200000 MiB
[info] Using turn restrictions
[info] Found 3 exceptions to turn restrictions:
[info]   motorcar
[info]   motor_vehicle
[info]   vehicle
[info] Parsing in progress..
[info] Parse Data Thread Finished
[info] Parsing finished after 30715.2 seconds
[extractor] Sorting used nodes        ... ok, after 143.888s
[extractor] Erasing duplicate nodes   ... ok, after 139.396s
[extractor] Sorting all nodes         ... ok, after 1714.05s
[extractor] Sorting used ways         ... ok, after 26.8297s
[extractor] Sorting restrctns. by from... ok, after 27.0008s
[extractor] Fixing restriction starts ... ok, after 51.7519s
[extractor] Sorting restrctns. by to  ... ok, after 0.514714s
[extractor] Fixing restriction ends   ... ok, after 21.687s
[info] usable restrictions: 239868
[extractor] Confirming/Writing used nodes     ... ok, after 1361.9s
[extractor] setting number of nodes   ... ok
[extractor] Sorting edges by start    ... ok, after 823.143s
[extractor] Setting start coords      ... ok, after 1745.91s
[extractor] Sorting edges by target   ... ok, after 816.605s
[extractor] Setting target coords     ... ok, after 2459.75s
[extractor] setting number of edges   ... ok
[extractor] writing street name index ... ok, after 2.49211s
[info] Processed 466710264 nodes and 492962846 edges
[debug] parsed 307841 blocks from pbf with 307843 groups
[info] extraction finished after 39996.6s
[info] To prepare the data for routing, run: ./osrm-prepare /home/osm/world.osrm
```
osrm-prepare output:

```
osm@osm:~/Project-OSRM/build$ ./osrm-prepare /home/osm/planet.osrm
[info] Input file: planet.osrm
[info] Restrictions file: planet.osrm.restrictions
[info] Profile: profile.lua
[info] Threads: 8
[info] Importing n = 474303136 nodes 
[info]  and 500969903 edges 
[info] Graph loaded ok and has 500775953 edges
[info] 253440 restrictions, 156106 bollard nodes, 591435 traffic lights
[info] Generating edge-expanded graph representation
[info] Removing graph geometry while preserving topology
. 10% . 20% . 30% . 40% . 50% . 60% . 70% . 80% . 90% . 100%
[info] removed 391713288 nodes
[info] Geometry successfully removed:
  compressed edges: 117868600
  compressed geometries: 901295140
  longest chain length: 15754
  cmpr ratio: 0.130777
  avg chain length: 7.64661
[info] new nodes: 82589845, edges 217998514
[info] Node compression ratio: 0.174129
[info] Edge compression ratio: 0.217688
[info] Identifying components of the road network
. 10% . 20% . 30% . 40% . 50% . 60% . 70% . 80% . 90% . 100%
[info] identified: 392139038 many components
[info] generating edge-expanded nodes
. 10% . 20% . 30% . 40% . 50% . 60% . 70% . 80% . 90% . 100%
[info] Generated 500711920 nodes in edge-expanded graph
[info] generating edge-expanded edges
. 10% . 20% . 30% . 40% . 50% . 60% . 70% . 80% . 90% . 100%
[info] Generated 500711920 edge based nodes
[info] Node-based graph contains 206786534 edges
[info] Edge-expanded graph ...
[info]   contains 415987129 edges
[info]   skips 318119 turns, defined by 252586 restrictions
[info]   skips 177186228 U turns
[info]   skips 199315 turns over barriers
[info] building r-tree ...
[info] constructing r-tree of 500711920 edge elements build on-top of 474303136 coordinates
[info] finished r-tree construction in 6833.23 seconds
[info] using software based CRC32 computation
[info] CRC32: 0
[info] writing node map ...
[info] initializing contractor
merged 631108 edges out of 831974258
contractor finished initalization
Contractor is using 4 threads
initializing elimination PQ ...ok
preprocessing 206786534 nodes .... 10% . 20% . 30% . 40% . 50% . 60% . [flush 135210318 nodes]  70% . 80% . 90% . 100%
[info] Contraction took 33588.7 sec
[info] Getting edges of minimized graph
. 10% . 20% . 30% . 40% . 50% . 60% . 70% . 80% . 90% . 100%
[info] Serializing compacted graph of 1161923091 edges
[info] Building node array
[info] Building edge array
[info] Preprocessing : 220477 seconds
[info] Expansion  : 2708.89 nodes/sec and 1181.02 edges/sec
[info] Contraction: 6156.43 nodes/sec and 34592.7 edges/sec
[info] finished preprocessing
```

Overall (extract+prepare planet) about 3-4 days on my setup.

### User-Contributed Story №3

* Hardware: Dual Socket, 16 Opteron cores, 160 GB RAM, shared storage (so there may be some runtime fluctuations due to that).
* Software: OSRM 4.5.0, Ubuntu 14.04; Full Planet 2015-01-21

Profile car.lua:
* extract: 06:06 (6 hours and 6 minutes), peak memory usage: 8 GB; results in a 23 GB .osrm file
* prepare: 07:58, peak memory usage: 120 GB
* routed: eats 29 GB memory after startup

Profile cbf-routing-profiles/bike-touring.lua:
* extract: 07:36, peak memory usage: 8 GB
* prepare: 20:35, peak memory usage: 146 GB (and possibly a few bytes of swap)
* routed: eats 40 GB memory after startup
* stxxl-file was around 150 GB (no exact numbers, sorry)

Profile bicycle.lua:
* extract: 07:56, peak memory usage: 8 GB; results in a 33 GB .osrm file
* prepare: 13:57, peak memory usage: 138 GB
* routed: eats 43 GB RAM after startup
