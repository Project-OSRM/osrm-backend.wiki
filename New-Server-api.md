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
  
- `version`: Version of the protocol implemented by the service.
- `profile`: Mode of transportation, is determined by the profile that is used to prepare the data

A parameter that is supported by all plugins is the `loc` parameter that specifies a coordinate on a street segment.
To have more control over which street segment the nearest neighbour search will snap to, there exist a few common
options that need to be specified _after_ the corresponding `loc` paramater.

|Parameter   |Values                                          |Description                                                                |
|------------|------------------------------------------------|---------------------------------------------------------------------------|
|loc         |lat,lon `float,float`                           |Location of the via point                                                  |
|bearing     |value,range `integer 0 .. 360,interger 0 .. 360`|Specify after each `loc`. Limits the search to segments with given bearing.|
|radius      |`integer >= 0` or `unlimited` (default)         |Specify after each `loc`. Limits the search to given radius in meters.     |
|hint        |Base64 `string`                                 |Specify after each `loc`. Hint to derive position in street network.       |

If the `hint` parameter is used the following needs to be passed as well:

|Parameter   |Values                                          |Description                                                                |
|------------|------------------------------------------------|---------------------------------------------------------------------------|
|checksum    |`integer`                                       |Checksum of the `hint` parameters.                                         |

For efficiency multiple locations can be passed using a polyline:

|Parameter   |Values                                          |Description                                                                |
|------------|------------------------------------------------|---------------------------------------------------------------------------|
|locs        |Encoded polyline                                |Location of the via point encoded as [polyline](https://www.npmjs.com/package/polyline) |

#### Examples

```
http://{server}/{service}/{version}/{profile}.json?loc=54.1,34.02&radius=1000&bearing=270,10&loc=54.4,41.2&radius=100
```

### Response

Every response object has a `status` field.

```
{
code: status_type
}
```

Where `status_type` is on one of the strings below or service dependent:

| Type               | Description                                                                      |
|--------------------|----------------------------------------------------------------------------------|
| `ok`               | Request could be processed as expected.                                          |
| `invalid-service`  | Service name is invalid.                                                         |
| `invalid-parameter`| Parameter name is invalid.                                                       |
| `invalid-version`  | Version is not found.                                                            |
| `invalid-value`    | Value of parameter is invalid.                                                   |
| `no-segment`       | One of the supplied input coordinates could not snap to street segment.          |
| `too-big`          | The request size violates one of the service specific request size restrictions. |

All other status types are service dependent.

## Service `nearest`

Snaps a coordinate to the street network and returns the nearest n matches.

### Request

```
http://{server}/nearest/v1/{profile}.json?loc={lat,lon}&number={number}
```

In addition to the general parameters outlined above the following are supported by this service.

|Parameter   |Values                        |Description                                         |
|------------|------------------------------|----------------------------------------------------|
|number      |`integer >= 1` (default `1`)  |Number of nearest segments that should be returned. |

### Response

- `code` if the request was successful `ok` otherwise see the service dependent and general status codes.
- `waypoints` array of `Waypoint` objects sorted by distance to the input coordinate. Each object has at least the following additional properties:
  - `distance`: Distance in meters to the supplied input coordinate.

## Service `route`

### Request

```
http://{server}/route/v1/{profile}.json?loc={lat,lon}[&hint={hint}&bearing={value,range}&radius={radius}&uturn={}]&loc={lat,lon}...
```

In addition to the general parameters outlined above the following are supported by this service.

|Parameter   |Values                                          |Description                                                                |
|------------|------------------------------------------------|---------------------------------------------------------------------------|
|uturn       |`false` (default), `true`                       |Specify after each `loc`. Enables/disables u-turn at the via.              |
|alternative |`true`, `false` (default)                       |Return an alternative route                                                |
|instructions|`true`, `false` (default)                       |Return route instructions for each route                                   |
|geometry    |`none` (default), `polyline`, `array`, `geojson`|Return route geometry                                                      |
|z           |`0 ... 18` (default)                            |Zoom level used for compressing the route geometry accordingly             |

### Response

- `code` if the request was successful `ok` otherwise see the service dependent and general status codes.
- `waypoints`: Array of `Waypoint` objects representing all waypoints in order:
- `routes`: An array of `Route` objects, ordered by descending recommendation rank.

In case of error the following `status_type`s are supported in addition to the general ones:

| Type              | Description     |
|-------------------|-----------------|
| `no-route`        | No route found. |

All other fields might be undefined.

## Service `table`

This computes duration tables for the given via points. Allows for both symmetric and asymmetric tables.

### Query

Symmetrical:

```
http://{server}/table/v1/{profile}.json?loc={lat,lon}&loc={lat,lon}
```

Asymmetrical:

```
http://{server}/table/v1/{profile}.json?src={lat,lon}&src={lat,lon}&dst={lat,lon}
```

In addition to the general parameters outlined above the following are supported by this service.
`table` supports `src` and `dst` parameters for asymmetrical tables in addition to the general bi-directional `loc` parameter .

|Parameter   |Values                    |Description                                                   |
|------------|--------------------------|--------------------------------------------------------------|
|src         |lat,lon                   |Location of the via point for rectangular matrix              |
|dst         |lat,lon                   |Location of the via point for rectangular matrix              |

Using the `src` and `dst` parameters excludes the usage of `loc`. If `src` is used at least one `dst` needs to be supplied and reciprocal.
All options for `loc` work just as well for `src` and `dst`.

For efficiency the following poyline-based parameters are supported as well:

|Parameter   |Values                                          |Description                                                                |
|------------|------------------------------------------------|---------------------------------------------------------------------------|
|srcs        |Encoded polyline                                |Location of the via point encoded as [polyline](https://www.npmjs.com/package/polyline) |
|dsts        |Encoded polyline                                |Location of the via point encoded as [polyline](https://www.npmjs.com/package/polyline) |

Usage of the polyline parameters excludes usage of of the single coordinate parameters like `dst`, `src` and `loc`.
`srcs` and `dsts` exclude the usage of `locs`.

### Response

- `code` if the request was successful `ok` otherwise see the service dependent and general status codes.
- `durations` array of arrays that stores the matrix in row-major order. `durations[i][j]` gives the travel time from
  the i-th via to the j-th via point. Values are given in seconds.
- `sources` array of `Waypoint` objects describing all sources in order
- `destinations` array of `Waypoint` objects describing all destinations in order

In case of error the following `status_type`s are supported in addition to the general ones:

| Type              | Description     |
|-------------------|-----------------|
| `no-table`        | No route found. |

All other fields might be undefined.

## Service `match`

Map matching matches given GPS points to the road network in the most plausible way.
Please note the request might result multiple sub-traces. Large jumps in the timestamps (>60s) or improbable transitions lead to trace splits if a complete matching could not be found.
The algorithm might not be able to match all points. Outliers are removed if they can not be matched successfully.

### Request

```
http://{server}/table/v1/{profile}.json?loc={lat,lon}
```

In addition to the general parameters outlined above the following are supported by this service.

|Parameter   |Values                                          |Description                                                                                                         |
|------------|------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
|t           |`integer` UNIX-like timestamp                   |Specify after each `loc`. Timestamp of the preceding point.                                                         |
|radius      |`integer >= 0` (default 5m)                     |Specify after each `loc`. Standart deviation of GPS precision used for map matching. If applicable use GPS accuracy.|
|classify    |`true`, `false` (default)                       |Return a confidence value for this matching.                                                                        |
|instructions|`true`, `false` (default)                       |Return route instructions for each route                                                                            |
|geometry    |`none` (default), `polyline`, `array`, `geojson`|Return route geometry                                                                                               |
|z           |`0 ... 18` (default is `18`, no simplification) |Zoom level used for compressing the route geometry accordingly                                                      |

### Response
- `code` if the request was successful `ok` otherwise see the service dependent and general status codes.
- `tracepoints`: Array of `Ẁaypoint` objects representing all points of the trace in order. Each `Waypoint` object has the following additional properties:
  - `matchings_index`: Index to `matchings` of the sub-trace the point was matched to. `undefined` if the point was omited.
- `matchings`: An array of `Route` objects that assemble the trace. Each `Route` object has the following additional properties:
  - `confidence`: Confidence of the matching. Depends on the `classify` parameter.
    
     | classify |                                                     |
     |----------|-----------------------------------------------------|
     | true     | `float` value between 0 and 1. 1 is very confident. |
     | false    | undefined                                           |

In case of error the following `status_type`s are supported in addition to the general ones:

| Type              | Description         |
|-------------------|---------------------|
| `no-matchings`    | No matchings found. |

All other fields might be undefined.

## Service `trip`

The trip plugin solves the Traveling Salesman Problem using a greedy heuristic (farthest-insertion algorithm).
The returned path does not have to be the shortest path, as TSP is NP-hard it is only an approximation.
Note that if the input coordinates can not be joined by a single trip (e.g. the coordinates are on several disconnected islands)
multiple trips for each connected component are returned.

### Request

```
http://{server}/trip/v1/{profile}.json?loc={lat,lon}
```
|Parameter   |Values                                          |Description                                                                                                         |
|------------|------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
|instructions|`true`, `false` (default)                       |Return route instructions for each route                                                                            |
|geometry    |`none` (default), `polyline`, `array`, `geojson`|Return route geometry                                                                                               |
|z           |`0 ... 18` (default)                            |Zoom level used for compressing the route geometry accordingly                                                      |

### Response

- `code` if the request was successful `ok` otherwise see the service dependent and general status codes.
- `waypoints`: Array of `Waypoint` objects representing all waypoints in input order. Each `Waypoint` object has the following additional properties:
  - `trips_index`: Index to `trips` of the sub-trip the point was matched to.
  - `position_index`: Index of the point in the trip.
- `trips`: An array of `Route` objects that assemble the trace.

In case of error the following `status_type`s are supported in addition to the general ones:

| Type              | Description         |
|-------------------|---------------------|
| `no-trips`        | No trips found.     |

All other fields might be undefined.

## Result objects

### Route

Represents a route through (potentially multiple) via points.

#### Properties

- `distance`: The distance traveled by the route, in `float` meters.
- `duration`: The estimated travel time, in `float` number of seconds.
- `overview_geometry`: The simplified geometry of the route, depending on the `geometry` parameter. See `RouteStep`'s `geometry` field for a parameter documentation.
  Simplification level is governed by the `z` parameter.
- `legs`: The legs between the given waypoints, an array of `RouteLeg` objects.

#### Example

### RouteLeg

Represents a route between two waypoints.

#### Properties

- `distance`: The distance traveled by this route leg, in `float` meters.
- `duration`: The estimated travel time, in `float` number of seconds.
- `summary`: A short, human-readable summary of of the route (e.g., major roads traversed).
- `steps`: Depends on the `instructions` parameter.
   
   | instructions |                                                                       |
   |--------------|-----------------------------------------------------------------------|
   | true         | array of `RouteStep` objects describing the turn-by-turn instructions |
   | false        | undefined                                                             |

#### Example

### RouteStep

A step consists of a maneuver such as a turn or merge, followed
by a distance of travel along a single way to the subsequent
step.

#### Properties

- `distance`: The distance of travel from the maneuver to the subsequent step, in `float` meters.
- `duration`: The estimated travel time, in `float` number of seconds.
- `geometry`: The unsimplified geometry of the route segment, depending on the `geometry` parameter.
  
  | geometry |                 |
  |----------|-----------------|
  | none     | undefined       |
  | polyline | [polyline](https://www.npmjs.com/package/polyline) with precision 6 in [lat,lon] encoding |
  | array    | `[[lat,lon], ...]`|
  | geojson  | GeoJSON `LineString` geometry (not wrapped by a GeoJSON feature!)|
  
- `way_name`: The name of the way along which travel proceeds.
- `mode`: A string signifying the mode of transportation.
- `maneuver`: A `StepManeuver` object representing the maneuver.

#### Example

### StepManeuver

#### Properties

- `type`: A string enumerating the type of maneuver.
  
  | `type`            | Description                               |
  |-------------------|-------------------------------------------|
  | `continue`        | Continue straight on a new road.          |
  | `bear right`      | Turn slightly right.                      |
  | `turn right`      | Turn right.                               |
  | `sharp right`     | Turn sharp right.                         |
  | `u-turn`          | Do a U-Turn.                              |
  | `sharp left`      | Turn slightly left.                       |
  | `turn left`       | Turn left.                                |
  | `bear left`       | Turn sharp left.                          |
  | `waypoint`        | Reached a waypoint.                       |
  | `depart`          | Depart at current location.               |
  | `enter roundabout`| Enter a roundabout.                       |
  | `arrive`          | Arrive at the target location.            |
  
  New maneuver types may be introduced in the future without an API version change.
- `location`: A `lat, lon` pair describing the location of the turn.
- `heading_before`: The clockwise angle from true north to the
  direction of travel immediately before the maneuver.
- `heading_after`: The clockwise angle from true north to the
  direction of travel immediately after the maneuver.

New properties (potentially depending on `type`) may be introduced in the future without an API version change.

### Waypoint

Object used to describe waypoint on a route.

#### Properties

- `way_name` Name of the street the coordinate snapped to
- `location` Array that contains the `[lat, lon]` pair of the snapped coordinate
- `hint` Unique internal identifier of the segment (ephemeral, not constant over data updates)
   This can be used on subsequent request to significantly speed up the query and to connect multiple services.
   E.g. you can use the `hint` value obtained by the `nearest` query as `hint` values for `route` inputs.
