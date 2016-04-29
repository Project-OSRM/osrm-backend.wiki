![OSRM logo](http://project-osrm.org/images/osrm_logo.svg)

# Welcome to Open Source Routing Machine (OSRM) Wiki

Open Source Routing Machine computes shortest paths in a graph. It was designed to run well with map data from the OpenStreetMap Project. 

* [[General instructions|Running-OSRM]] to get the toolchain up and running.
* Documentation of the [[server API|Server-API-v5,-current]].
* Projects [[using OSRM|Websites-and-projects-using-OSRM]].
* See the list of [all wiki pages](https://github.com/DennisOSRM/Project-OSRM/wiki/_pages).

Check out the [online demo](http://map.project-osrm.org/). To contact us use the [mailing list](http://lists.openstreetmap.org/listinfo/osrm-talk).

1. Installation & configuration
 * [[Building|Building-OSRM]]
 * [[Running|Running-OSRM]]
 * Setup [[on EC2|Building-and-Running-OSRM-on-EC2]] or [[on Heroku|Building-and-Running-OSRM-on-Heroku]]
 * Deployment [[using Chef|Deployment-using-Chef]]
 * Monitoring using a [Nagios plugin](https://github.com/rodo/nagios-plugins-osrm)
 * Configuring and using [[Shared Memory|Configuring-and-using-Shared-Memory]]
 * [[Integrating third party raster data|Integrating third party raster data]]
2. The public demo server
 * [[Demo server]] and its [[API usage policy|Api-usage-policy]]
 * [[Data processing timings|Data-processing-timings]]
4. Documentation
  * [Profiles](https://github.com/Project-OSRM/osrm-backend/blob/master/docs/profiles.md)
  * [HTTP API](https://github.com/Project-OSRM/osrm-backend/blob/master/docs/http.md) of `osrm-routed` 
  * [C++ Library API](https://github.com/Project-OSRM/osrm-backend/blob/master/docs/libosrm.md) of `libosrm`
  * [[Nodejs Library API|node-osrm-api]] of `node-osrm`
  * Internals
    * [[Graph representation|Graph-representation]]
    * [[Quick start to Code|Quick-start-to-Code]]
5. Development
 * [[Coding guidelines|Coding-Standards]]
 * [[Cucumber test suite|Cucumber-Test-Suite]]
 * [[Build matrix|OSRM-Build-Matrix-(develop-branch)]]
 * [[Debugging routing errors|Debugging]]
 * [[Code Review|Code-Review]]
