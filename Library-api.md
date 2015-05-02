# Library API

## C++ library interface

OSRM can be used as shared library instead of using it through the HTTP interface and `osrm-routed`.

## Setup

```cpp
// set config options such as file paths or shared memory
libosrm_config lib_config;
OSRM routing_machine(lib_config);
```

## Query

```cpp
RouteParameters route_parameters;
route_parameters.geometry = true;
route_parameters.service = "viaroute";
route_parameters.output_format = "json";

// start_coordinate
route_parameters.coordinates.emplace_back(52.519930 * COORDINATE_PRECISION,
                                          13.438640 * COORDINATE_PRECISION);
// target_coordinate
route_parameters.coordinates.emplace_back(52.513191 * COORDINATE_PRECISION,
                                          13.415852 * COORDINATE_PRECISION);
osrm::json::Object json_result;
const int result_code = routing_machine.RunQuery(route_parameters, json_result);
```

`RouteParameters` encodes the parameters to the service in an identical to the [[HTTP API|Server-api]].

### Result

The `json_result` object will contain the response as JSON-like object.
The structure is identical to what is returned by `osrm-routed` [[on a HTTP request|Server-api]].
Indeed this response is only the serialized format of this object.

### Example

For an minimal example see [tools/simpleclient.cpp](https://github.com/Project-OSRM/osrm-backend/blob/master/tools/simpleclient.cpp).

## NodeJS language bindings

Using OSRM in server side projects we **recommend** the official [NodeJS bindings](https://github.com/Project-OSRM/node-osrm).
See the projects README for some examples of how to use the interface.

