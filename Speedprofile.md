## speedprofile.ini

The speed profile is not hardcoded in code, but can be set through an ini file. The first section of the file specifies the profile which is used. Consider the following example:


> [bike]<br>
> 	trunk           = 16<br>
> 	trunk_link      = 16<br>
> 	primary         = 16<br>
> 	primary_link    = 16<br>
> 	secondary       = 16<br>
> 	secondary_link  = 16<br>
> 	tertiary        = 16<br>
> 	unclassified    = 16<br>
> 	residential     = 16<br>
> 	living_street   = 16<br>
> 	service         = 16<br>
> 	track		= 16<br>
> 	cycleway	= 16<br>
> 	path		= 16<br>
> 	ferry		= 5<br>
> 	pier		= 5<br>
> 	obeyPollards	= no<br>
> 	obeyOneways	= yes<br>
> 	useRestrictions = no<br>
> 	accessTag	= bicycle<br>

A list of highways is given with corresponding average speeds. Additionally, ferries and piers are also accessible. The last four options set if pollards are passable, if oneways should be treated as such and if turn restrictions should be obeyed. Note that this mostly refers to motorized vehicles. The last tag specifies the type of vehicle as used in the access tag inside the OSM data.