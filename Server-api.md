# OSRM Server API

OSRM (partially) implements _HTTP 1.1_ and serves queries much like normal web servers do.

## Available Services 

OSRM features three services currently. These are:

1. Location of a nearest node of the road network to a given coordinate (_locate_).
2. Location of a nearest point on any street segment of the road network for a given coordinate. (_nearest_)
3. Computation of a shortest path on the road network between two coordinates given an ordered list of via points (_viaroute_).
4. Computation of distance tables. Given a list of locations a matrix is returned containing the travel time for all combinations of trips.

## Anatomy of the query string
The general layout of a query is much like [query strings](http://en.wikipedia.org/wiki/Query_string) for http. Once OSRM is started it listens for incoming connections. Let's assume a server called _server_ listens on port 5000. 

Then any service can be queried through

> http://server:5000/_service_?param1=value&param2=value&...&paramX=value

## Location Queries

Locating points on the road network can be done either by using the command _nearest_ or _locate_. If you are unsure whether to use the _nearest_ or the _locate_ service, then rule of thumb says you should use _nearest_.

The nearest neighbor locationing relies on an external memory data structure on the hard drive. To keep the number of disk accesses low, it searches only a limited area around the input coordinate.


### Locating a Node

A nearest node point is queried by sending a request formatted as follows:

> http://server:5000/locate?loc=_lat_,_lon_

where _lat_ and _lon_ are latitude and longitude of the respective coordinate. For example, the following query will ask for the closest node to a certain location in Berlin, Germany:

> http://server:5000/locate?loc=52.4224,13.333086

The answer that is returned looks like this:

```JSON
{
    "status": 0,
    "mapped_coordinate": [
        52.41427,
        13.32626
    ]
}
```

### Nearest point on a street

A nearest point on a street segment is queried by sending a request formatted as follows:

> http://server:5000/nearest?loc=_lat_,_lon_

where _lat_ and _lon_ are latitude and longitude of the respective coordinate. For example, the following query will ask for a closest point on any street segment to a certain location in Berlin, Germany:

> http://server:5000/nearest?loc=52.4224,13.333086

The answer that is returned looks like this:

```JSON
{
    "status": 0,
    "mapped_coordinate": [
        52.42259,
        13.33383
    ],
    "name": "Mariannenstraße"
}
```

### Additional parameters (JSONP)

Using the syntax above, the answer comes formatted as JSON, which can be further processed by many programming languages without much further ado. The output can also be formatted as JSONP, e.g. 

> http://server:5000/nearest?loc=52.555485441735,13.342227642887&jsonp=function

returns the JSON output wrapped by _function()_, which is easily processable by Javascript:

```JSONP
function({"status":0,"result":[52.55567, 13.34252]"})
```
The _jsonp_ parameter works for _nearest_, _locate_ and _timestamp_.

## Requesting routes

Basic point to point queries between the coordinates (_lat1_,_lon1_) and (_lat2_,_lon2_) are requested like this:

> http://server:5000/viaroute?loc=_lat1_,_lon1_&loc=_lat2_,_lon2_

To route via certain coordinates list them in the query string in the order of appearance (currently limited to 25 max points):

> http://server:5000/viaroute?loc=_lat1_,_lon1_&loc=_lat2_,_lon2_&loc=_lat3_,_lon3_&loc=_lat4_,_lon4_&...&_latX_,_lonX_

Be sure, not to actually put three dots '...' in the query string, but one '&loc=_lat_,_lon_' per via coordinate.

### Output

The output is formatted as JSON. In this example, the route Germany and has no via points besides start and destination.

```JSON
{
    "status": 0,
    "status_message": "Found route between points",
    "route_geometry": "_lbw~A}}ijOzSe~@vMc_@eYe]qEcFaFoD}GqBmTqBgEyBuCiF{JeX_KgUyUq\\eo@ueA}G{MXqBc@iFuAkBv@}EbL}R|oBc}C",
    "route_instructions": [
        [
            "10",
            "Schulstraße",
            126,
            0,
            18,
            "126m",
            "SE",
            116
        ],
        [
            "7",
            "Am Rahmtor",
            57,
            2,
            11,
            "57m",
            "NE",
            38
        ],
        [
            "1",
            "Marktplatz",
            94,
            3,
            17,
            "94m",
            "NE",
            35
        ],
        [
            "2",
            "Eppsteiner Straße",
            274,
            8,
            50,
            "274m",
            "NE",
            45
        ],
        [
            "11-2",
            "Feldbergstraße",
            310,
            17,
            29,
            "310m",
            "E",
            112
        ],
        [
            "15",
            "",
            0,
            20,
            0,
            "",
            "N",
            0
        ]
    ],
    "route_summary": {
        "total_distance": 883,
        "total_time": 135,
        "start_point": "Marienstraße",
        "end_point": "Feldbergstraße"
    },
    "alternative_geometries": [
        "_lbw~A}}ijO~UhSrLnF~Ocs@bGg\\nIuRpi@weA~cAknBdEoGqs@kbC{B_L}]ktAcDeW]aLoDuQcLaa@gQus@ke@ds@yl@|`A"
    ],
    "alternative_instructions": [
        [
            [
                "10",
                "Marienstraße",
                72,
                0,
                11,
                "72m",
                "SW",
                209
            ],
            [
                "7",
                "Altkönigstraße",
                66,
                2,
                12,
                "66m",
                "SE",
                116
            ],
            [
                "1",
                "K 772",
                701,
                3,
                82,
                "701m",
                "SE",
                117
            ],
            [
                "1",
                "Liebfrauenstraße",
                151,
                12,
                19,
                "151m",
                "E",
                84
            ],
            [
                "7",
                "Feldbergstraße",
                201,
                16,
                22,
                "201m",
                "NW",
                319
            ],
            [
                "15",
                "",
                0,
                18,
                0,
                "",
                "N",
                0
            ]
        ]
    ],
    "alternative_summaries": [
        {
            "total_distance": 1194,
            "total_time": 148,
            "start_point": "Marienstraße",
            "end_point": "Feldbergstraße"
        }
    ],
    "route_name": [
        "Eppsteiner Straße",
        "Feldbergstraße"
    ],
    "alternative_names": [
        [
            "K 772",
            "Feldbergstraße"
        ]
    ],
    "via_points": [
        [
            50.20232,
            8.574447
        ],
        [
            50.202712,
            8.582738
        ]
    ],
    "via_indices": [
        0,
        51
    ],
    "alternative_indices": [
        0,
        45
    ]
}
```

The geometry of the route is transferred in encoded form. See [here](http://code.google.com/apis/maps/documentation/utilities/polylinealgorithm.html) for a definition of the format. The route geometry is compressed with a precision of six digits. See [here](https://github.com/DennisSchiefer/Project-OSRM-Web/blob/develop/WebContent/routing/OSRM.RoutingGeometry.js) for a proper JavaScript implementation.

Driving directions are given as integer numbers as defined in the source file [data_structures/turn_instructions.hpp](https://github.com/Project-OSRM/osrm-backend/blob/master/data_structures/turn_instructions.hpp).

All the fields are described in [[Output Json]]

### Alternative routes
If alternatives are requested (alt=true), following arrays may contain elements, one for each alternate route:
alternative_geometries: array of route_geometry
alternative_instructions: array of route_instructions
alternative_summaries: Array of route_summary
alternative_names: Array of route_name

### Additional parameters
A number of additional parameters can be appended to the query:

* `&z={0,...,18}` specifies the zoom level and compresses the route geometry accordingly. Low zoom levels will also cause OSRM to ignore small isolated islands when picking the start/end location. The default value is **18**, which implies that when it is not specified in the query result may not found any road cause of using small unconnected part.

* `&output={json, gpx}` format the output as JSON or GPX. [Default: JSON]

* `&jsonp=_function_` See [Additional parameters (JSONP)](#additional-parameters-jsonp)

* `&instructions={true, false}` Return route instructions for each route  [Default: false]

* `&alt={true, false}` Return an alternative route [Default: true]

* `&geometry={true, false}` Return route geometry [Default: true]

## Distance tables

Requesting distance tables is very similar to requesting a route. The general layout of a distance table query is the following:

> http://server:5000/table?loc=_lat1_,_lon1_&loc=_lat2_,_lon2_&loc=_lat3_,_lon3_&loc=_lat4_,_lon4_&...&_latX_,_lonX_

Consider the following example:

> http://localhost:5000/table?loc=52.554070,13.160621&loc=52.431272,13.720654&loc=52.554070,13.720654&loc=52.554070,13.160621&z=14

gives the following resulting table:

```JSON
{
    "distance_table": [
        [
            0,
            26084,
            22942,
            26989
        ],
        [
            26319,
            0,
            30810,
            19607
        ],
        [
            22782,
            30482,
            0,
            37495
        ],
        [
            27376,
            19415,
            37693,
            0
        ]
    ]
}
```

The results are network distance, i.e. travel-time, in 10th of seconds.

## Map matching

Map matching matches given GPS points to the road network in the most plausible way. Currently the algorithm
works best with trace data that has a sample resolution of 5-10 samples/min.
Please note the request might result multiple sub-traces. Large jumps in the timestamps (>60s) or improbable transitions lead to trace splits if a complete matching could not be found.
The algorithm might not be able to match all points. Outliers are removed if they can not be matched successfully. The ```indices``` array contains the indices of the input location that could be matched.

> http://server:5000/match?loc=lat1,lon1&t=0&loc=lat2,lon2&t=7&loc=lat3,lon3&t=14&geometry=false&classify=true

Example:

> https://router.project-osrm.org/match?loc=52.542648,13.393252&t=1424684612loc=52.543079,13.394780&t=1424684616&loc=52.542107,13.397389&t=1424684620

```JSON
{
   "matchings":
   [
     {
      "matched_points":[[52.542648,13.393252], [52.543056,13.394707], [52.542107,13.397389]],
      "indices": [0, 1, 2],
      "geometry": "oj}ecBgumpXuX{yA@A|tAccAoYobB"
     }
   ]
}
```

Parameters:

* ```loc=LAT,LNG``` GPS point _REQUIRED_

* ```t=TIMESTAMP_SEC``` e.g. seconds since UNIX epoch _OPTIONAL_

* ```gps_precision=DOUBLE``` standard deviation of GPS points in m _DEFAULT: -1 (auto)_

* ```geometry=BOOLEAN``` send geometry of the matched route _DEFAULT: true_

* ```matching_beta=DOUBLE``` parameter specific to the road network, see paper[1] _DEFAULT: -1 (auto)_

[1] Hidden Markov Map Matching Through Noise and Sparseness"; P. Newson and J. Krumm; 2009; ACM.

# HTTP Pipelining

As noted at the top of this page, OSRM only partially implements _HTTP 1.1_. Notably absent is support for [_pipelining_](http://en.wikipedia.org/wiki/HTTP_pipelining), which allows multiple requests to be served over a single socket. [OSRM Issue #531](/Project-OSRM/osrm-backend/issues/531) has some documented workarounds.

# API Usage Policy

You are welcome to query our server for routes, if you adhere to the [API Usage Policy](API Usage Policy).