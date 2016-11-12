**NOTE**: these numbers are outdated for current OSRM, the memory needs are currently much higher.

### User-Contributed Stories

Hardware:

|Component|                       |
|---------|-----------------------|
|CPU|Dual Socket, 16 Opteron cores|
|RAM| 160 GB RAM|
|Disk|shared storage|
|OS|Ubuntu 14.04|
|Data|Full Planet 2015-01-21|
|OSRM version|4.5.0|

`car.lua`:

|Measurement    |extract|contract|routed|
|---------------|-------|-------|------|
|time/hours     |06:06  |07:58  |  /   |
|peak memory/GB |8      |120    |29    |

`cbf-routing-profiles/bike-touring.lua`:

|Measurement    |extract|contract|routed|
|---------------|-------|-------|------|
|time/hours     |07:36  |20:35  |  /   |
|peak memory/GB |8      |146    |40    |
|stxxl/GB       |150    |150    | /    |

`bicycle.lua`

|Measurement    |extract|contract|routed|
|---------------|-------|-------|------|
|time/hours     |07:56  |13:57  |  /   |
|peak memory/GB |8      |138    |43    |

