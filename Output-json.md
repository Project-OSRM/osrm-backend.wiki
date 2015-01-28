Describe output in json format

# Viaroute Plugin

Described in [Descriptors/JSONDescriptor.h](https://github.com/DennisOSRM/Project-OSRM/blob/master/Descriptors/JSONDescriptor.h).

## version

## status

*  0 - SUCCESSFUL
* 207 - NO_ROUTE

## status_message

* Found route between points
* Cannot find route between points

## route_geometry

String, route encode with [[Encoded polyline algorithm|https://developers.google.com/maps/documentation/utilities/polylinealgorithm]]

## route_instructions

Route instructions are returned in an array. Each part is an array of **8** fields
["instruction","streetname",length,position,time,"length","earth_direction",azimuth]

Example: ["Turn left","High Street",200,4,10,"200m","NE",22.5]

* 0 - driving directions : integer numbers as defined in the source file [DataStructures/TurnInstructions.h](https://github.com/Project-OSRM/osrm-backend/blob/master/data_structures/turn_instructions.hpp).  
(See also language specific formatting [here] (https://github.com/Project-OSRM/osrm-frontend/blob/master/WebContent/localization/OSRM.Locale.en.js#L112-132)).

* 1 - way name (string)

* 2 - length in meters (integer)

* 3 - position

* 4 - time in seconds

* 5 - length with unit (string)

* 6 - Direction abreviation (string) N: north, S: south, E: east, W: west, NW: North West, ...

* 7 - azimuth (float)

## via_indices 

is an integer array that contains the position of Start, End as also way points. This correspond to the position entry in route_instruction. In the time of writing there is a Bug so that this is not correspondent to the position of the route_instruction.  https://github.com/DennisOSRM/Project-OSRM/issues/1020

## route_summary

* total_distance : (integer) total length in meters

* total_time : (integer) total trip time in seconds

* start_point : (string)

* end_point : (string)

## route_name
Array of strings giving the name of roads. 

## via_points
Array of via points, each via point is an array of coordinates: [lat, lon]

## hint_data

* checksum : integer

* locations : Array of locations

# Alternatives
If alternatives are requested (alt=true), following arrays may contain elements, one for each alternate route:

## alternative_geometries
Array of route_geometry

## alternative_instructions
Array of route_instructions

## alternative_summaries
Array of route_summary

## alternative_names
Array of route_name