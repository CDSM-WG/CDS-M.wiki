# APDS #

APDS is a consensus-built international standard establishing a common language for data elements and definitions in the parking, transportation, and mobility sector that helps to facilitate seamless integration, compatibility, and communication between parking entities, the automotive industry, IT developers, map and app providers, as well as other stakeholders.

## Reference ##
[source](https://www.allianceforparkingdatastandards.org/)

## Data concepts ##  
* Places (and their Occupancy)
* Rates
* Right specifications
* Assigned rights
* Sessions
* Observations

## Modifications ##

-

## CDS-M Details ##

### Configurable fields ###
The fields in the JSON are described here, but only those that need explanation. The values in the building block, are fixed, unless they are between square brackets ([]).

| name | required | value | description |
|---|---|---|---|
|version|*|[1.1 < version < 2.1]|The allowed version(s), comma separated. Replace this value by f.x. "1.2,2.0,2.1"|
|url|*|[url]|The URL where this file can be found|
|refreshRate||[refresh rate]|The refresh frequency. Specified in 8601 Duration (see https://en.wikipedia.org/wiki/ISO_8601#Durations). f.x. "PT5M" for 5 minutes.|

### Dimensions ###

| name | value | argumentation |
|---|---|---|
|privacy|A|It doesn't contain any personal information|
|implementationEffort|C|It is an interface (API, JSON). It requires an online backoffice.| 
|reusability|B|Reusable, since the information is an ISO standard|
|domain|B|When applied in the domain city-transport operator, it would be an A, but this standard is made to exchange data in the mobility domain. Not a perfect fit.|