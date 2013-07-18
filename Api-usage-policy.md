We are in principle happy for our demo server to be queried from external users. We don't give any guarantees though and expect anyone to adhere to the following rules:

* Excessive use (e.g. distance tables) is not allowed.
* Clearly display appropriate data license attribution ([ODbL](http://opendatacommons.org/licenses/odbl/)) and the source of your routes ([OSRM](http://project-osrm.org)).
* Valid User-Agent identifying application. Faking another app's User-Agent WILL get you blocked.
* If known, a valid HTTP Referer. See [Wikipedia](http://en.wikipedia.org/wiki/HTTP_referer) for an explanation.

# API Implementation

We expect all external users to [implement the API](https://github.com/DennisOSRM/Project-OSRM/wiki/Server-api) as efficiently as possible. The following is a must:

* the coordinate hinting mechanism needs to be implemented.
* The route geometry must be queried by &geomformat=cmp, which is an implementation of [Googles Polyline Algorithm Format](http://code.google.com/apis/maps/documentation/utilities/polylinealgorithm.html).

# Distance Tables

Distance table computation is not allowed. It is regarded as excessive usage.

# Server name

The server is reachable on host **router.project-osrm.org**

# Register your external App/Service/Whatever

Write a mail to info@project-osrm.org to let us know that you are using our service.

# Changes to this policy

This policy may change at any time subject to the needs and constraints of the project. Commercial services, or those that seek donations, should be especially aware that access may be withdrawn at any point: you may no longer be able to serve your paying customers if access is withdrawn. 

# Blocked IPs

The following IPs have been black listed for repeated violation of the usage policy

* 83.69.246.92
* 77.41.138.46
* 87.103.175.16
* 77.41.137.122
* 62.16.62.144
* 217.118.66.33
* 212.163.31.17
* 62.193.53.107
* 82.109.252.34
* 77.186.53.244
* 178.134.34.29
* 82.82.166.126
* 87.148.117.54
* 46.214.126.41
* 94.43.21.87
* 93.211.85.132
* 37.24.145.15
* 82.82.160.6
* 84.136.121.25
* 217.251.133.181
* 188.169.60.3
* 86.106.49.124
* 87.184.153.159

# Credits
We thank the [OSM Tile Usage Policy](http://wiki.openstreetmap.org/wiki/Tile_usage_policy) that served as a skeleton for this page.
