# OSRM Server API

The HTTP interface provided by `osrm-routed` (partially) implements _HTTP 1.1_ and serves queries much like normal web servers do.

The general structure of all queries looks like this:

```
http://{server address}/{service}?{parameter}={value}
```
Example:

```
http://127.0.0.1:5000/locate?loc=52.4224,13.333086
```

The response is returned as JSON object by default. If you call from within Javascript and want to specify a callback function that should be called use the `jsonp={callback name}` parameter.

## Available Services

Each service is implemented as a plugin for OSRM. Currently the following services are available:

| Service     |           Description                                     |
|-------------|-----------------------------------------------------------|
| `viaroute`  | shortest path between given coordinates                   |
| `nearest`   | returns the nearest street segment for a given coordinate |
| `locate`    | returns coordinate snapped to nearest node                |
| `table`     | computes distance tables for given coordinates            |
| `match`     | matches given coordinates to the road network             |

## Service: `locate`

### Query

```
http://{server}/locate?loc={lat,lon}
```

|Parameter|Description|
|---------|-----------|
|loc|Location of the node as latitude longitude pair separated by a comma|

### Response

* `status` Status code. Should be 0.
* `mapped_coordinate` Array that contains the `[lat, lon]` pair of the snapped coordinate

### Example

Query
```
http://router.project-osrm.org/locate?loc=52.4224,13.333086
```

Response:
```JSON
{
    "status": 0,
    "mapped_coordinate": [
        52.41427,
        13.32626
    ]
}
```

## Service `nearest`

### Query

```
http://{server}/nearest?loc={lat,lon}
```

|Parameter|Description|
|---------|-----------|
|loc|Location of the node as latitude longitude pair separated by a comma|

### Response

* `status` Status code. Should be 0.
* `name` Name of the street the coordinate snapped to
* `mapped_coordinate` Array that contains the `[lat, lon]` pair of the snapped coordinate

### Example

Query
```
http://router.project-osrm.org/locate?loc=52.4224,13.333086
```

Response:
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