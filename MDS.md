The [Mobility Data Specification](https://github.com/openmobilityfoundation/mobility-data-specification) (MDS) helps cities interact with companies who operate vehicles in the public right-of-way. MDS is a key piece of digital infrastructure that supports the effective implementation of mobility policies for [over 115 cities](https://www.openmobilityfoundation.org/mds-users/) around the world.

## Reference ##
[source](https://github.com/openmobilityfoundation/mobility-data-specification)

## Data concepts ##
MDS has described the endpoints for cities and mobility providers. The mobility provider has a 'provider' module, and the city ('regulatory agencies') has the other modules: 'agency', 'policy', 'geography', 'jurisdiction' and 'metrics'.

<i>Provider</i>  

|Concept|Remark|
|---|---|
|trips| A trip represents a journey taken by a mobility as a service customer with a geo-tagged start and stop point. |
|routes| Geographical representation of the trip |
|status changes| The status of the inventory of vehicles available for customer use. |
|reports| aggregated monthly file|
|special groups| to be used in the reports |
|events| The /events endpoint is a near-realtime feed of status changes, designed to give access to as recent as possible series of events. |
|stops| Stop information should be updated on a near-realtime basis by providers who operate docked mobility devices in a given municipality. |
|vehicles| The /vehicles is a near-realtime endpoint and returns the current status of vehicles in an agency's [Jurisdiction](https://github.com/openmobilityfoundation/mobility-data-specification/blob/main/general-information.md#definitions) and/or area of agency responsibility |

# TO DO #

## Modifications ##

* In vehicle_status / free_bike_status the vehicle id can be misused, and track where vehicles are rented and where vehicles are returned. This conflicts with privacy regulations; people tend to rent the same bike/scooter and their whereabouts are discoverable.

## CDS-M Details ##

### Configurable fields ###
The fields in the JSON are described here, but only those that need explanation. The values in the building block, are fixed, unless they are between square brackets ([]).

| name | required | value | description |
|---|---|---|---|
|exchangeType|*|must be <i>API</i> OR <i>file-based</i>|Both options are valid; dependent on the chosen value, authentication can be different.| 
|version|*|[1.1 < version < 2.1]|The allowed version(s), comma separated. Replace this value by f.x. "1.2,2.0,2.1"|
|url|*|[url]|The URL where this file (or endpoint) can be found, f.x. "https://example.transporter.com/gbfs/system_regions.json"|
|refreshRate||[refresh rate]|The refresh frequency. Specified in 8601 Duration (see https://en.wikipedia.org/wiki/ISO_8601#Durations). f.x. "PT5M" for 5 minutes.|

### Dimensions ###

| name | value | argumentation |
|---|---|---|
|privacy|A|<b>Availability</b>: When implemented as described on Github-GBFS, with rotating IDs, it is almost impossible to derive personal movements. Therefore it is marked as an A. When it is misused (fixed IDs), it drops to C.<br>When it is used together with a use case about origin-destination, it fits the purpose, and it can rise again to B. Be aware of the [[GDPR mitigative actions]] you have to take!<br><b>Others</b>: no personal information, A.|
|implementationEffort|B|When it is implemented as separate files, it is the simplest implementation, an A. This limits also the possibility to authenticate, and the available assets files more or less require an API endpoint solution. Therefore it is marked as a B.| 
|reusability|A|<b>Availability</b>: This data can be applied in several domains, to exchange between TO and MPs, towards route planners and to cities. Whenever a modification is made (static ids), it drops directly to E.<br><b>Others</b>: fully reusable, A|
|interoperability|A|This is a worldwide standard (A).|
|domain|B|When applied in the domain city-transport operator, it would be an A, but this standard is made to exchange data in the mobility domain. Not a perfect fit.|

