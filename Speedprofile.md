(Note: this page is outdated. Profiles are now written as LUA scripts. For an example, see https://github.com/DennisOSRM/Project-OSRM/blob/master/profiles/testbot.lua)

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
> 	accessTags	= bicycle,vehicle,access<br>
>       accessRestrictionKeys = destination,private,delivery<br>
>       accessForbiddenKeys = no,private,agricultural,forestery<br>
>       accessForbiddenDefault = path<br>

A list of highways is given with corresponding average speeds. Additionally, ferries and piers are also accessible. The next three options set if pollards are passable, if oneways should be treated as such and if turn restrictions should be obeyed. Note that this mostly refers to motorized vehicles. 
The last four tags are related to handling of the access tags in OSM data. `accessTags` specifies which tags are of interest for the type of vehicle. Order is important, if multiple tags are found then the leftmost tag will be used to determine the access. `accessRestrictionKeys` and `accessForbiddenKeys` each contain a list of access values that indicate either restricted or no access on the way. Finally, `accessForbiddenDefault` sets the highway types where the vehicle has only access if an explicit access tag allows so. This may be a list as well.