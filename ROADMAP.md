This page intends to list the current VSS roadmap. Historically VSS has released a major relase (new concepts or bakward incompatible changes) about once a year or every second year, and minor releases around twice a year. It has so far been driven on ad-hoc basis, when there is no major work in progress and someone say that they would benefit from a release a release has been created. VSS has so far always been developed on master-branch only, and whether next release would be a minor a major has been decided by looking on what has been changed. There are current discussions on changing to a more regular are predictable release cadence

See the [CHANGELOG](https://github.com/COVESA/vehicle_signal_specification/blob/master/CHANGELOG.md) for already merged or decided changes.
## Coming Releases

### Version 3.1

Planned for End of February 2023. 

Changes:
* Signals added
* Experimental support for structs as type for JSON
* Possibility to specify unit file

### Version 4.0

Planned for End of April 2023

Major topics:
* Struct support, hopefully for all or most exporters
* Units specified in VSS rather than vss-tools

Possible topic:
* Changed instantiation using driver as reference rather than left/right, e.g. "driver door" rather than "left door" (or "right door" for RHD vehicle)

## Major features in discussion

This is a list of features that has been discussed over the last years and could be candidates for future releases, if there is interest and resources available.

* Formal split of VSS syntax and catalog - Today this repo contains both the catalog and the syntax to define the catalog. The syntax could be moved to a separate project/repo as it possibly could be reused for other catalogs
* Support of multiple trees - Today it is expected (by e.g. tooling) that there is only one tree (The `Vehicle`tree), it couldd be valid to support multiple trees
* Cross-reference between trees - Assume e.g. there is a separate tree for charging station data, how can then a VSS signal point/reference to an instance of chargingstation, for example if you want a signal "NearestChargingStation"
* Using ontology as source format - using a more expressive/structured format as source instead of vspec. If vspec is needed. it can be generated from ontology.
* Agreeing on recommended extended attributes for specific purposes, e.g. for mapping DBC CAN messages to VSS signals