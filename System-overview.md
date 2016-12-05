# System overview

[Overview diagram](https://docs.google.com/drawings/d/1WasZ9y0zXZGY8pitCVQJtOJBOV5oE22HTk8fbbt5IjY/edit)

![System overview diagram](https://docs.google.com/drawings/d/e/2PACX-1vQlzDWJeFm-1WzwTgtMQTkzY99dSkjg9XXCG43ARtlhIp7VZrJ2mIf6McWxN2QmpkLiQ83XCTov-dkI/pub?w=2557&h=1737)

# Software components
| Component | Description |
| ------------- | ------------- |
| terraref.org | Primary website, maintained via [Github pages](https://github.com/terraref/terraref.github.io) |
| Clowder | Primary user interface |
| Clowder-dev | Development instance |
| BETYdb | Database for experimental context, agronomic management, and trait data |
| BETYdb-dev| Development instance |
| Globus| Primary data transfer and access |
| iRODS| iCommands for data transfer to Cyverse?|
| Globus monitor  |  Process to monitor status of Globus transfers and ingest data to Clowder |
| Gantry cache monitoring scripts | Scripts to monitor the Gantry cache, validate transfers, produce reports |
| Nagios/checkmk | External monitoring/alert system |
| Extractors | Primary data processing mechanism in compute pipeline |
| CyVerse | External system used to store genetics data?| 
| CoGe |  Genetics pipeline endpoint|
| ROGER | NSF MRI system with block storage, compute, cloud (openstack), gridftp capabilities  |


## Clowder

Clowder is used for the following:
* Metadata storage (primary data stored on filesystem)
* Divice/sensor and calibration data
* Search: [46](https://github.com/terraref/computing-pipeline/issues/46)
* Tool server: [204](https://github.com/terraref/computing-pipeline/issues/204)
* Access control
* API
* Extractor pipeline
* PostGIS/Geostreams API
* Launching batch extractors: [195](https://github.com/terraref/computing-pipeline/issues/195)


## BETYdb

BETYdb is used for the following:

* Agronomic metadata: [57](https://github.com/terraref/reference-data/issues/57)
* Field measurements: [46](https://github.com/terraref/reference-data/issues/46), [61](https://github.com/terraref/reference-data/issues/61), 
* Site-level metadata: [7](https://github.com/terraref/reference-data/issues/7)
* Experimental design: [97](https://github.com/terraref/computing-pipeline/issues/97)
* Trait data: [193](https://github.com/terraref/computing-pipeline/issues/193), [33](https://github.com/terraref/computing-pipeline/issues/33)
* Site/treatment/genotypes: [54](https://github.com/terraref/computing-pipeline/issues/54)
* Plot-level data: [186](https://github.com/terraref/computing-pipeline/issues/186), [167](https://github.com/terraref/computing-pipeline/issues/167)
* API access: [9](https://github.com/terraref/reference-data/issues/9)