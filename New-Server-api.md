## HTTP API

### Request

```
http://{server}/{service}/{version}/{profile}/{query}.json?option=value&option=value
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
- `query`: String of format `{location};{location}[;{location} ...]` or `locs:{polyline}`. The format of `location` is discussed below.

Passing any `option=value` is optional. The `location` field is has the following syntax:

```
lat:{lat},lon:{lon},parameter:value,..
```

Ordering of `parmater:value` pairs does not matter.

|Parameter   |Short name|Values                                                  |Description                                                                |
|------------|----------|--------------------------------------------------------|---------------------------------------------------------------------------|
|lat         |lt        |`float`                                                 |**Required** Latitude of the location point                                             |
|lon         |ln        |`float`                                                 |**Required** Longitude of the location point                                            |
|bearing     |b         |`{value}+-{range}` `integer 0 .. 360+-interger 0 .. 360`|Limits the search to segments with given bearing.                          |
|radius      |r         |`double >= 0` or `unlimited` (default)                  |Limits the search to given radius in meters.                               |
|hint        |h         |Base64 `string`                                         |Hint to derive position in street network.                                 |

For efficiency multiple locations can be passed using a polyline:

|Parameter   |Values                                          |Description                                                                |
|------------|------------------------------------------------|---------------------------------------------------------------------------|
|locs        |Encoded polyline                                |Locations encoded as [polyline](https://www.npmjs.com/package/polyline)    |

#### Examples

```
http://router.project-osrm.org/route/v1/driving/lat:52.517037,lon:13.388860;lat:52.529407,lon:13.397634,bearing:0;lat:52.523219,lon:13.428555.json?geometry=false
```

```
http://router.project-osrm.org/route/v1/driving/lt:52.517037,ln:13.388860;lt:52.529407,ln:13.397634,b:0;lt:52.523219,ln:13.428555.json?geometry=false
```

```
http://router.project-osrm.org/route/v1/driving/locs:qikdcB}~dpXkkHzp@ac@hE{gHxi@qlC}iS{I}fFYoKrgD{aZfIqMcQwQawA_lArN}oKpGqvA~`EgqI|jBtrBjson?geometry=false
```

### Response

Every response object has a `status` field.

```
{
code: {status_type},
message: {message}
}
```

Where `status_type` is on one of the strings below or service dependent:

| Type               | Description                                                                      |
|--------------------|----------------------------------------------------------------------------------|
| `ok`               | Request could be processed as expected.                                          |
| `invalid-query`    | Query string is invalid.                                                         |
| `invalid-service`  | Service name is invalid.                                                         |
| `invalid-parameter`| Parameter name is invalid.                                                       |
| `invalid-version`  | Version is not found.                                                            |
| `invalid-value`    | Value of parameter is invalid.                                                   |
| `no-segment`       | One of the supplied input coordinates could not snap to street segment.          |
| `too-big`          | The request size violates one of the service specific request size restrictions. |

`message` is a **optional** human-readable error message. All other status types are service dependent.

## Service `nearest`

Snaps a coordinate to the street network and returns the nearest n matches.

### Request

```
http://{server}/nearest/v1/{profile}/{query}.json?number={number}
```

Where `query` only supports a single `location` entry.

The following options are supported for this service:

|Option      |Values                        |Description                                         |
|------------|------------------------------|----------------------------------------------------|
|number      |`integer >= 1` (default `1`)  |Number of nearest segments that should be returned. |

### Response

- `code` if the request was successful `ok` otherwise see the service dependent and general status codes.
- `waypoints` array of `Waypoint` objects sorted by distance to the input coordinate. Each object has at least the following additional properties:
  - `distance`: Distance in meters to the supplied input coordinate.

### Examples

Querying nearest three snapped locations of `52.517037,13.388860` with a bearing between `20° - 340°`.

```
http://router.project-osrm.org/nearest/v1/driving/lat:52.517037,lon:13.388860,b:0+-20.json?number=3
```

## Service `route`

### Request

```
http://{server}/route/v1/{profile}/{query}.json?alternative={true|false}&instructions={true|false}&geometry={none|polyline|array|geojson}&zoom={0..18}
```

In addition to the general `query` parameters outlined above the following `location` paramters are supported by this service.

|Parameter   |Short name|Values                                          |Description                                                                |
|------------|----------|------------------------------------------------|---------------------------------------------------------------------------|
|uturn       |u         |`false` (default), `true`                       |Enables/disables u-turn at the location.                                   |

The following options are supported:

|Option      |Values                                          |Description                                                                |
|------------|------------------------------------------------|---------------------------------------------------------------------------|
|alternative |`true`, `false` (default)                       |Return an alternative route                                                |
|instructions|`true`, `false` (default)                       |Return route instructions for each route                                   |
|geometry    |`none` (default), `polyline`, `array`, `geojson`|Return route geometry                                                      |
|zoom        |`0 ... 18` (default)                            |Zoom level used for compressing the route geometry accordingly             |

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

This computes duration tables for the given locations. Allows for both symmetric and asymmetric tables.

### Query

In addition to the general `location` parameters outlined above the following are supported by this service.

|Parameter   |Short name|Values                             |Description                                                                                                          |
|------------|----------|-----------------------------------|---------------------------------------------------------------------------------------------------------------------|
|dir         |d         |`orig`, `dest` and `both` (default)|Direction in which the location should be used. `orig`/`dest` only enable usage origin and destination respecitively |

For efficiency the following poyline-based parameters are supported as well instead of the `location` encoding:

|Parameter   |Values                                          |Description                                                                         |
|------------|------------------------------------------------|------------------------------------------------------------------------------------|
|origs       |Encoded polyline                                |Origin locations encoded as [polyline](https://www.npmjs.com/package/polyline)      |
|dests       |Encoded polyline                                |Destination locations encoded as [polyline](https://www.npmjs.com/package/polyline) |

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

#### Examples

Returns a `3x3` matrix:
```
http://router.project-osrm.org/table/v1/driving/lat:52.517037,lon:13.388860;lat:52.529407,lon:13.397634,bearing:0;lat:52.523219,lon:13.428555.json
```

Returns a `1x3` matrix:
```
http://router.project-osrm.org/table/v1/driving/lat:52.517037,lon:13.388860;lat:52.529407,lon:13.397634,d:dest;lat:52.523219,lon:13.428555,d:dest.json
```

Returns a asymmetric matrix with `qikdcB}~dpXkkHzp@ac@hE{gHxi@qlC}iS{I}fFYoKrgD` origins and ```{aZfIqMcQwQawA_lArN}oKpGqvA~`EgqI|jBtrB``` destinations:
```
http://router.project-osrm.org/table/v1/driving/origs:qikdcB}~dpXkkHzp@ac@hE{gHxi@qlC}iS{I}fFYoKrgD;dests:{aZfIqMcQwQawA_lArN}oKpGqvA~`EgqI|jBtrB.json
```

## Service `match`

Map matching matches given GPS points to the road network in the most plausible way.
Please note the request might result multiple sub-traces. Large jumps in the timestamps (>60s) or improbable transitions lead to trace splits if a complete matching could not be found.
The algorithm might not be able to match all points. Outliers are removed if they can not be matched successfully.

### Request

```
http://{server}/match/v1/{profile}/{query}.json?classify={true|false}&instructions={true|false}&geometry={none|polyline|array|geojson}&zoom={0..18}
```

In addition to the general `location` parameters outlined above the following are supported by this service.

|Parameter   |Short name|Values                        |Description                                                                               |
|------------|----------|------------------------------|------------------------------------------------------------------------------------------|
|timestamp   |t         |`integer` UNIX-like timestamp |Timestamp of the preceding point.                                                         |
|radius      |r         |`double >= 0` (default 5m)    |Standart deviation of GPS precision used for map matching. If applicable use GPS accuracy.|

The following options are supported for this service:

|Option      |Values                                          |Description                                                   |
|------------|------------------------------------------------|--------------------------------------------------------------|
|classify    |`true`, `false` (default)                       |Return a confidence value for this matching.                  |
|instructions|`true`, `false` (default)                       |Return route instructions for each route                      |
|geometry    |`none` (default), `polyline`, `array`, `geojson`|Return route geometry                                         |
|zoom        |`0 ... 18` (default is `18`, no simplification) |Zoom level used for compressing the route geometry accordingly|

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
http://{server}/trip/v1/{profile}/{query}.json?instructions={true|false}&geometry={none|polyline|array|geojson}&zoom={0..18}
```

|Parameter   |Values                                          |Description                                                    |
|------------|------------------------------------------------|---------------------------------------------------------------|
|instructions|`true`, `false` (default)                       |Return route instructions for each route                       |
|geometry    |`none` (default), `polyline`, `array`, `geojson`|Return route geometry                                          |
|zoom        |`0 ... 18` (default)                            |Zoom level used for compressing the route geometry accordingly |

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
  Simplification level is governed by the `zoom` parameter.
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
