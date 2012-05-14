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

> http://server:5000/locate?loc=_lat_,_lon_

where _lat_ and _lon_ are latitude and longitude of the respective coordinate. For example, the following query will ask for the closest node to a certain location in Berlin, Germany:

> http://server:5000/locate?loc=52.4224,13.333086

The answer that is returned looks like this:

```JSON
{
    "version": 0.3,
    "status": 0,
    "mapped_coordinate": [
        52.41427,
        13.32626
    ],
    "transactionId": "OSRM Routing Engine JSON Locate (v0.3)"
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
    "version": 0.3,
    "status": 0,
    "mapped_coordinate": [
        52.42259,
        13.33383
    ],
    "name": "Mariannenstraße",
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

> http://server:5000/viaroute?loc=_lat1_,_lon1_&loc=_lat2_,_lon2_

To route via certain coordinates list them in the query string in the order of appearance:

> http://server:5000/viaroute?loc=_lat1_,_lon1_&loc=_lat2_,_lon2_&loc=_lat3_,_lon3_&loc=_lat4_,_lon4_&...&_latX_,_lonX_

Be sure, not to actually put three dots '...' in the query string, but one '&loc=_lat_,_lon_' per via coordinate.

### Output

The output is formatted as JSON. In this example, the route is in Berlin, Germany and has two via points.

```JSON
{
    "version": 0.3,
    "status": 0,
    "status_message": "Found route between points",
    "route_summary": {
        "total_distance": 7800,
        "total_time": 927,
        "start_point": "Bamberger Straße",
        "end_point": "Oranienstraße"
    },
    "route_geometry": "qkl_I_`lpAmA_@fEmk@aAgEKm@uEiSjDGiDg\\}DBtHy{@qJgCfCy[kFeHmJwByIqKbLiR~JyHxCeMmPcJd@gYeErEaC}OcGjCo@cVdAKqA_W{MnAUsWtIdGlPcz@mJuH`CyM|@_@SoBxCwP",
    "route_instructions": [
        [
            "Head",
            "Bamberger Straße",
            44,
            0,
            53,
            "44m",
            "N",
            14.14
        ],
        [
            "Turn right",
            "Geisbergstraße",
            500,
            1,
            600,
            "500m",
            "E",
            100.35
        ],
        [
            "Turn slight left",
            "Motzstraße",
            77,
            2,
            92,
            "77m",
            "NE",
            61.75
        ],
        [
            "Continue",
            "Martin-Luther-Straße",
            16,
            3,
            11,
            "16m",
            "NE",
            66.97
        ],
        [
            "Continue",
            "Motzstraße",
            249,
            4,
            300,
            "249m",
            "NE",
            61.22
        ],
        [
            "Turn right",
            "Eisenacher Straße",
            95,
            5,
            114,
            "95m",
            "S",
            178.36
        ],
        [
            "Turn left",
            "Nollendorfstraße",
            330,
            6,
            396,
            "330m",
            "E",
            73.63
        ],
        [
            "Turn left",
            "Maaßenstraße",
            104,
            7,
            272,
            "104m",
            "N",
            345.23
        ],
        [
            "Turn right",
            "Bülowstraße",
            719,
            8,
            813,
            "719m",
            "E",
            90
        ],
        [
            "Turn right",
            "Steinmetzstraße",
            210,
            9,
            252,
            "210m",
            "N",
            11.57
        ],
        [
            "Turn right",
            "Kurfürstenstraße",
            320,
            10,
            329,
            "320m",
            "E",
            102.22
        ],
        [
            "Turn slight left",
            "Dennewitzstraße",
            164,
            11,
            169,
            "164m",
            "NE",
            38.03
        ],
        [
            "Continue",
            "Flottwellstraße",
            445,
            12,
            607,
            "445m",
            "NE",
            23.32
        ],
        [
            "Turn slight right",
            "B 96",
            725,
            14,
            847,
            "725m",
            "SE",
            151.08
        ],
        [
            "Turn left",
            "Möckernstraße",
            330,
            17,
            489,
            "330m",
            "N",
            11.58
        ],
        [
            "Turn slight right",
            "Hallesche Straße",
            298,
            18,
            307,
            "298m",
            "E",
            102.51
        ],
        [
            "Continue",
            "Stresemannstraße",
            143,
            19,
            93,
            "143m",
            "NE",
            61.62
        ],
        [
            "Turn sharp right",
            "Hedemannstraße",
            196,
            20,
            236,
            "196m",
            "NE",
            60.62
        ],
        [
            "Turn left",
            "Wilhelmstraße",
            148,
            21,
            247,
            "148m",
            "N",
            340.76
        ],
        [
            "Turn right",
            "Puttkamerstraße",
            250,
            22,
            258,
            "250m",
            "E",
            83.58
        ],
        [
            "Turn right",
            "Friedrichstraße",
            39,
            23,
            46,
            "39m",
            "S",
            173.93
        ],
        [
            "Turn left",
            "Besselstraße",
            263,
            24,
            270,
            "263m",
            "E",
            80.59
        ],
        [
            "Turn left",
            "Markgrafenstraße",
            263,
            25,
            317,
            "263m",
            "N",
            353.57
        ],
        [
            "Turn right",
            "Rudi-Dutschke-Straße",
            267,
            26,
            341,
            "267m",
            "E",
            84.62
        ],
        [
            "Turn sharp right",
            "Lindenstraße",
            207,
            27,
            186,
            "207m",
            "SW",
            206.95
        ],
        [
            "Turn left",
            "Ritterstraße",
            709,
            28,
            1001,
            "709m",
            "SE",
            115.77
        ],
        [
            "Turn slight left",
            "Lobeckstraße",
            226,
            29,
            271,
            "226m",
            "NE",
            27.26
        ],
        [
            "Turn slight right",
            "Oranienstraße",
            173,
            30,
            113,
            "173m",
            "SE",
            113.38
        ],
        [
            "Enter round-about and leave at second exit",
            "Oranienstraße",
            208,
            33,
            112,
            "208m",
            "SE",
            118.31
        ]
    ],
    "via_points": [
        [
            52.50432,
            13.388
        ],
        [
            52.50405,
            13.40142
        ]
    ],
    "hint_data": {
        "checksum": 384295224,
        "locations": [
            "6SMAAPsAAAA1AAAAxgAAAFv6JV7ZOMs_yRpQABBaFAC",
            "rBEDAO4FAAAbAAAAcwAAAElc-Ddxd8g_gB1QALBtFAC",
            "piQAAPsNAADPAAAAswAAAMsBlGUAMOE_ZR1QAO5yFAC",
            "nmUAABIGAAAsAAAAQgAAALBRwvrYw9k_5BxQANJ3FAD"
        ]
    },
    "transactionId": "OSRM Routing Engine JSON Descriptor (v0.3)"
}
```

The geometry of the route is transferred in encoded form. See [here](http://code.google.com/apis/maps/documentation/utilities/polylinealgorithm.html) for a definition of the format.

## Hinting coordinates

The above reply has a section _hint_data_. This gives (encoded) information about the true start and endpoints. If a route quere is very similar the previous one, this can give the answer faster. 

**Any client implementing the API is supposed to adhere to the following:**

* Append `&checksum=...` to the URI where ... is the checksum from _hint_data.checksum_. 
* Furthermore append `&hint=...` after each `&loc=...` parameter if it did not change from the previous request.
* If a coordinate has changed, then don't give any hint.
* Hints have to be placed directly behind the corresponding `&loc=...` parameter.

### Additional parameters

A number of additional parameters can be appended to the query:
* &z={0,...,18} specifies the zoom level and compresses the route geometry accordingly.

* &output={json, gpx} format the output as JSON or GPX. JSON is default.

* &jsonp=_function_

* &instructions={true, false} suppress turn instructions. default is 'true'.

# API Usage Policy

You are welcome to query our server for routes, if you adhere to the [API Usage Policy](API Usage Policy).