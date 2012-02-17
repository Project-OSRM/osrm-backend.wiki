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

If you are unsure whether to use the _neareast_ or the _locate_ service, then rule of thumb says you should use _nearest_.

### Requesting a Route

Basic point to point queries are requested like this

> http://server:5000/viaroute?start=52.555485441735,13.342227642887&dest=52.549170669465,13.349179928653