# OSRM Server API

OSRM (partially) implements http 1.1 and serves queries much like normal web servers do.

## Available Services 

OSRM features three services currenty. These are:

1. Location of a nearest node of the road network to a given coordinate (_locate_).
2. Location of a nearest point on any street segment of the road network for a given coordinate. (_nearest_)
3. Computation of a shortest path on the road network between two coordinates given an ordered list of via points (_viaroute_).

## Anatomy of the query string
The general layout of a query is much like [query strings](http://en.wikipedia.org/wiki/Query_string) for http. Once OSRM is started it listens for incoming connections. Let's assume a server called _server_ listens on port 5000. 

The any service can be queried through

> http://server:5000/_service_?param1=value&param2=value&...&paramX=value

## Location Queries

Locating points on the road network can be done either by using the command _nearest_ or _locate_. If you are unsure whether to use the _neareast_ or the _locate_ service, then rule of thumb says you should use _nearest_.

The nearest neighbor locationing relies on an external memory data structure on the harddrive. To keep the number of disk accesses low, it searches only a limited area around the input coordinate.


### Locating a Node

A nearest node point is queried by sending a request formatted as follows:

> http://server:5000/locate?_lat_&_lon_

where _lat_ and _lon_ are latitude and longitude of the respective coordinate. For example, the following query will ask for the closest node to a certain location in Berlin, Germany:

> http://server:5000/locate?52.555485441735&13.342227642887

The answer that is returned looks like this:

```JSON
{
    "version": 0.3,
    "status": 0,
    "result": [
        52.54847,
        13.3556
    ],
    "transactionId": "OSRM Routing Engine JSON Locate (v0.3)"
}
```

### Nearest point on a street

A nearest point on a street segment is queried by sending a request formatted as follows:

> http://server:5000/nearest?_lat_&_lon_

where _lat_ and _lon_ are latitude and longitude of the respective coordinate. For example, the following query will ask for a closest point on any street segment to a certain location in Berlin, Germany:

> http://server:5000/locate?52.555485441735&13.342227642887

The answer that is returned looks like this:

```JSON
{
    "version": 0.3,
    "status": 0,
    "result": [
        52.55567,
        13.34252
    ],
    "transactionId": "OSRM Routing Engine JSON Nearest (v0.3)"
}
```

### Additional parameters (JSONP)

Using the syntax above, the answer comes formatted as JSON, which can be further processed by many programming languages without much futher ado. The output can also be formatted as JSONP, e.g. 

> http://server:5000/nearest?52.555485441735&13.342227642887&jsonp=function

returns the JSON output wrapped by _function()_, which is easily processable by Javascript:

```JSONP
function({"version":0.3,"status":0,"result":[52.55567, 13.34252],"transactionId": "OSRM Routing Engine JSON Nearest (v0.3)"})
```
Note that the _jsonp_ parameter works for both _nearest_ and _locate_.

## Requesting routes

Basic point to point queries between the coordinates (_lat1_,_lon1_) and (_lat2_,_lon2_) are requested like this:

> http://server:5000/viaroute?start=_lat1_,_lon1_&dest=_lat2_,_lon2_

To route via certain coordinates (_lat3_,_lon3_), ..., (_latX_,_lonX_), append them one by one to the query string in the order of appearance:

> http://server:5000/viaroute?start=_lat1_,_lon1_&dest=_lat2_,_lon2_&via=_lat3_,_lon3_&via=_lat4_,_lon4_&...&_latX_,_lonX_

Be sure, not to actually put three dots '...' in the query string, but one '&via=_lat_,_lon_' per via coordinate.

### Output

The output is formatted as JSON. In this example, the route is in Berlin, Germany and has two via points.

```JSON
{
    "version": 0.3,
    "status": 0,
    "status_message": "Found route between points",
    "route_summary": {
        "total_distance": 1230,
        "total_time": 113,
        "start_point": "Alexandrinenstraße",
        "end_point": "Luckauer Straße"
    },
    "route_geometry": [
        [
            52.50153,
            13.40207
        ],
        [
            52.50218,
            13.40261
        ],
        [
            52.5034,
            13.40374
        ],
        [
            52.5051,
            13.40525
        ],
        [
            52.50458,
            13.40732
        ],
        [
            52.50374,
            13.41038
        ],
        [
            52.50368,
            13.41034
        ],
        [
            52.50361,
            13.41034
        ],
        [
            52.50353,
            13.41038
        ],
        [
            52.50346,
            13.41046
        ],
        [
            52.50343,
            13.41054
        ],
        [
            52.5034,
            13.41066
        ],
        [
            52.5034,
            13.41082
        ],
        [
            52.50344,
            13.41096
        ],
        [
            52.50353,
            13.4111
        ],
        [
            52.50345,
            13.41134
        ],
        [
            52.50294,
            13.41329
        ],
        [
            52.50428,
            13.41444
        ]
    ],
    "route_instructions": [
        [
            "Head",
            "Alexandrinenstraße",
            448,
            0,
            607,
            "448m",
            "NE",
            25.64
        ],
        [
            "Turn slight right",
            "Oranienstraße",
            375,
            3,
            223,
            "375m",
            "SE",
            113.12
        ],
        [
            "Enter round-about and leave at second exit",
            "Oranienstraße",
            160,
            14,
            114,
            "160m",
            "SE",
            118.31
        ],
        [
            "Turn slight left",
            "Luckauer Straße",
            165,
            16,
            154,
            "165m",
            "NE",
            27.74
        ]
    ],
    "via_points": [
        [
            52.50282,
            13.40321
        ],
        [
            52.50442,
            13.40787
        ]
    ],
    "route_data": {
        "checksum": 1063262426,
        "hint_array": [
            298359,
            18773,
            51795,
            300171
        ]
    },
    "transactionId": "OSRM Routing Engine JSON Descriptor (v0.3)"
}
```

### Additional parameters

A number of additional parameters can be appended to the query:
* &z={0,...,18} specifies the zoom level and compresses the route geometry accordingly.

* &output={json, gpx} format the output as JSON or GPX. JSON is default.

* &jsonp=_function_

* &geomformat=cmp gives the polyline as encoded string, see [here](http://code.google.com/apis/maps/documentation/utilities/polylinealgorithm.html).

* &instructions={true, false} suppress turn instructions. default is 'true'.