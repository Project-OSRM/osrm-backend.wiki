## HTTP API

### Request

```
http://{server}/{service}/{version}/{profile}.json?parameter=value&parameter=value
```

- `server`: location of the server. Example: `127.0.0.1:5000` (default)
- `service`: Name of the service to be used. Support are the following services:
  
    | Service     |           Description                                     |
    |-------------|-----------------------------------------------------------|
    | `route`     | shortest path between given coordinates                   |
    | `nearest`   | returns the nearest street segment for a given coordinate |
    | `table`     | computes distance tables for given coordinates            |
    | `match`     | matches given coordinates to the road network             |
    | `trip`      | Compute the shortest round trip between given coordinates |
  
- `version`: Version of the protocoll implemented by the service.
- `profile`: Mode of transportation, is determinded by the profile that is used to prepare the data

A paramter that is supported by all plugins is the `loc` parameter that specifies a coordinate on a street segment.
To have more control over which street segment the nearest neighbour search will snap to, there exist a few common
options that need to be specified _after_ the corresponding `loc` paramater.

|Parameter   |Values                                          |Description                                                                |
|------------|------------------------------------------------|---------------------------------------------------------------------------|
|loc         |lat,lon `float,float`                           |Location of the via point                                                  |
|bearing     |value,range `integer 0 .. 360,interger 0 .. 360`|Specify after each `loc`. Limits the search to segments with given bearing.|
|radius      |`integer >= 0` or `unlimited` (default)         |Specify after each `loc`. Limits the search to given radius in meters.     |
|hint        |Base64 `string`                                 |Specify after each `loc`. Hint to derive position in street network.       |

For efficiency multiple locations can be passed using a polyline:

|Parameter   |Values                                          |Description                                                                |
|------------|------------------------------------------------|---------------------------------------------------------------------------|
|locs        |Encoded polyline                                |Location of the via point encoded as [polyline](https://www.npmjs.com/package/polyline) |

#### Examples

```
http://{server}/{service}/{version}/{profile}.json?loc=54.1,34.02&radius=1000&bearing=270,10&loc=54.4,41.2&radius=100
```

### Response

On error the following object is returned.

```
{
error: error_type
}
```

Where `error_type` is on one of the strings below or service dependent:

| Type              | Description                                   |
|-------------------|-----------------------------------------------|
| `invalid-service` | Service name is invalid.                      |
| `invalid-paramter`| Parameter name is invalid.                    |
| `invalid-version` | Version is not found.                         |
| `invalid-value`   | Value of parameter is invalid.                |

All other error types are service dependent.

## Service `nearest`

Snapps a coordinate to the street network.

### Query

```
http://{server}/nearest/v1/{profile}.json?loc={lat,lon}
```

|Parameter   |Values                                          |Description                                                                |
|------------|------------------------------------------------|---------------------------------------------------------------------------|
|loc         |lat,lon                                         |Location of the via point                                                  |
|bearing     |value,range                                     |Specify after each `loc`. Limits the search to segments with given bearing.|

### Response

* `name` Name of the street the coordinate snapped to
* `point` Array that contains the `[lat, lon]` pair of the snapped coordinate
* `hint` Unique internal identifier of the segment.

## Service `route`

### Request

```
http://{server}/route/v1/{profile}.json?loc={lat,lon}[&hint={hint}&bearing={value,range}&radius={radius}&uturn={}]&loc={lat,lon}...
```

|Parameter   |Values                                          |Description                                                                |
|------------|------------------------------------------------|---------------------------------------------------------------------------|
|loc         |lat,lon `float,float`                           |Location of the via point                                                  |
|locs        |Encoded polyline                                |Location of the via point encoded as [polyline](https://www.npmjs.com/package/polyline) |
|uturn       |`false` (default), `true`                       |Specify after each `loc`. Enables/disables u-turn at the via.              |
|bearing     |value,range `integer 0 .. 360,interger 0 .. 360`|Specify after each `loc`. Limits the search to segments with given bearing.|
|radius      |`integer >= 0` or `unlimited` (default)         |Specify after each `loc`. Limits the search to given radius in meters.     |
|hint        |Base64 `string`                                 |Specify after each `loc`. Hint to derive position in street network.       |
|instructions|`true`, `false` (default)                       |Return route instructions for each route                                   |
|alternative |`true`, `false` (default)                       |Return an alternative route                                                |
|geometry    |`none` (default), `polyline`, `array`, `geojson`|Return route geometry                                                      |
|checksum    |`integer`                                       |Checksum of the `hint` parameters.                                         |
|z           |`0 ... 18` (default)                            |Zoom level used for compressing the route geometry accordingly             |

### Response

-   `vias`: Contains all waypoints in order. Each element is a JSON object representing a via of the route. They have at least the followin properites:
    - `point`: An array of `[lat, log]` describing the coordinate of the route
    - `name`: Name of the street the via is placed on.
-   `routes`: An array of route alternatives, ordered by descending
    recommendation rank. Each element is a JSON object with the
    following properties:
    -   `distance`: The distance traveled by the route, in integer meters.
    -   `duration`: The estimated travel time, in integer number of seconds.
    -   `summary`: A short, human-readable summary of of the route (e.g., major roads traversed).
    -   `geometry`: The geometry of the route, depending on the `geometry` parameter.
        
        | geometry |                 |
        |----------|-----------------|
        | none     | undefined       |
        | polyline | [polyline](https://www.npmjs.com/package/polyline) with precision 6 in [lat,lon] encoding |
        | array    | `[[lat,lon], ...]`|
        | geojson  | GeoJSON Feature with `LineString` geometry |
        
    -   `steps`: An array of route steps, the smallest unit of a route.
        A step consists of a maneuver such as a turn or merge, followed
        by a distance of travel along a single way to the subsequent
        step. Each element is a JSON object with the following
        properties:
        -   `distance`: The distance of travel from the maneuver to the
            subsequent step, in integer meters.
        -   `duration`: The estimated travel time, in integer number of
            seconds.
        -   `way_name`: The name of the way along which travel proceeds.
        -   `direction`: The approximate cardinal direction of travel
            following the maneuver ('N', 'NE', 'E', 'SE', 'S', 'SW',
            'W', or 'NW')
        -   `heading`: The clockwise angle from true north to the
            direction of travel immediately following the maneuver.
        -   `maneuver`: A JSON object representing the maneuver. It has at least the following properties:
            -   `type`: A string enumerating the type of maneuver. The
                following types are currently used:
                - `continue`
                - `bear right`
                - `turn right`
                - `sharp right`
                - `u-turn`
                - `sharp left`
                - `turn left`
                - `bear left`
                - `waypoint`
                - `depart`
                - `enter roundabout`
                - `arrive`
                New maneuver types may be introduced in the future without an API version change.
            -   `location`: A `lat, lon` pair describing the location of the turn.
            -   `mode`: A string signifying the mode of transportation.

In case of error the following `error_type`s are supported:

| Type              | Description                                   |
|-------------------|-----------------------------------------------|
| `no-segment`      | No matching street segment found.             |
| `no-route`        | No route found.                               |

## Service `table`

This computes duration tables for the given via points. Allows for both symmetric and asymmetric tables.

### Query

```
http://{server}/table/v1/{profile}.json?loc={lat,lon}&src={lat,lon}&dst={lat,lon}
```

In addition to the bi-directional `loc` parameter `table` supports `src` and `dst` parameters for asymmetrical tables.

|Parameter   |Values                    |Description                                                   |
|------------|--------------------------|--------------------------------------------------------------|
|src         |lat,lon                   |Location of the via point for rectangular matrix              |
|dst         |lat,lon                   |Location of the via point for rectangular matrix              |

Options for `loc` work just as well for `src` and `dst`.

For efficiency the following poyline-based parameters are supproted as well:

|Parameter   |Values                                          |Description                                                                |
|------------|------------------------------------------------|---------------------------------------------------------------------------|
|srcs        |Encoded polyline                                |Location of the via point encoded as [polyline](https://www.npmjs.com/package/polyline) |
|dests       |Encoded polyline                                |Location of the via point encoded as [polyline](https://www.npmjs.com/package/polyline) |


### Response

* `durations` array of arrays that stores the matrix in row-major order. `durations[i][j]` gives the travel time from
  the i-th via to the j-th via point. Values are given in seconds.
* `destinations` array of arrays that contains the `[lat, lon]` pair of the snapped coordinate
* `sources` array of arrays that contains the `[lat, lon]` pair of the snapped coordinate

## Service `match`

Map matching matches given GPS points to the road network in the most plausible way.
Please note the request might result multiple sub-traces. Large jumps in the timestamps (>60s) or improbable transitions lead to trace splits if a complete matching could not be found.
The algorithm might not be able to match all points. Outliers are removed if they can not be matched successfully.

### Request

```
http://{server}/table/v1/{profile}.json?loc={lat,lon}
```

|Parameter    |Values                        |Description                                                                              |
|-------------|------------------------------|-----------------------------------------------------------------------------------------|
|t            |`integer` UNIX-like timestamp |Timestamp of the preceding point                                                         |
|geometry     |`true` (default), `false`     |Return route geometry                                                                    |
|instructions |`true`, `false` (default)     |Return the instructions of the matched route, which each matched point as via.           |
|classify     |`true`, `false` (default)     |Return a confidence value for this matching                                              |
|gps_precision|float value (default: 5)      |Specify gps precision as standart deviation in meters. See [1]                           |
|matching_beta|float value (default: 10)     |Specify beta value for matching algorithm. See [1]                                       |

### Response

* `matchings` array containing an object for each partial sub-matching of the trace.
  * `matched_points` coordinates of the points snapped to the road network in `[lat, lon]`
  * `indices` array that gives the indices of the matched coordinates in the original trace
  * `geometry` geometry of the matched trace in the road network. If `compression` is `true` (the default), the geometry is compressed as [polyline](http://code.google.com/apis/maps/documentation/utilities/polylinealgorithm.html), but with 6 decimals. You can use the `npm` module [polyline](https://www.npmjs.com/package/polyline) to decompress it
  * `confidence` value between 0 and 1, where 1 is very confident. Please note that the correctness of this value depends highly on the assumptions about the sample rate mentioned above.
  * `instructions` see `route_instructions` of the `viaroute` service.
  * `hint_data` input for the `hint` and `checksum` parameter. This can be used to enable umambigious coordinate snapping when passed to services like `viaroute` and `trip`.

