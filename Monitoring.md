# Monitor OSRM with Nagios

Plugins exist to monitor all API functions, they are available at https://github.com/rodo/nagios-plugins-osrm

## ## It provide the following check

* * * check_osrm!PORT

* * * check_osrm_hello!PORT

* check_osrm_locate!PORT!LOCATION

* check_osrm_nearest!PORT!LOCATION

* check_osrm_viaroute!PORT!LOCATION_1!LOCATION_2

* * * check_osrm_viaroute_result!PORT!LOCATION_1!LOCATION_2
