# GBFS #

GBFS is a specification that allows to specify information about shared mobility. It originated in the bike industry, maintained by MobilityData. 

## Reference ##
[source](https://github.com/NABSA/gbfs/blob/v2.3/gbfs.md#files)

## Data concepts ##
It contains data about several data concepts, with the general idea that this data is relevant for the end-user and planning tools.

|Concept|Remark|
|---|---|
|General information| <b>system_information</b>: Details including system operator, system location, year implemented, URL, contact info, time zone.<br><b>station_information</b>: List of all stations, their capacities and locations. REQUIRED of systems utilizing docks.|
|Vehicle information|<b>vehicle_types</b>: Describes the types of vehicles that system operator has available for rent. REQUIRED of systems that include information about vehicle types in the free_bike_status.json file. If this file is not included, then all vehicles in the feed are assumed to be non-motorized bicycles.|
|Availability| <b>free_bike_status</b>: (as of v2.1) Describes all vehicles that are not currently in active rental. REQUIRED for free floating (dockless) vehicles. OPTIONAL for station based (docked) vehicles. Vehicles that are part of an active rental MUST NOT appear in this feed.  <br><b>vehicle_status</b> (after v2.1)<br><b>station_status</b>:Number of available vehicles and docks at each station and station availability. REQUIRED of systems utilizing docks.|
|Operating times|<b>system_calendar</b>: dates of operation for the system.<br><b>system_hours</b>: Hours of operation for the system.|
|Areas|<b>system_regions</b>: system_regions: Regions the system is broken up into.<br><b>geofencing_zones</b>: Geofencing zones and their associated rules and attributes.|
|Prices|<b>system_pricing_plans</b>: System pricing scheme.|
|Other|<b>system_alerts</b>: Current system alerts.|

## Modifications ##

The information above is sometimes altered to apply in other situations, like sharing information between the city and bike operators.  

* In vehicle_status / free_bike_status the vehicle id can be misused, to track where vehicles are rent and where vehicles are returned. This conflicts with privacy regulation; people tend to rent the same bike/scooter and their whereabouts are discoverable.