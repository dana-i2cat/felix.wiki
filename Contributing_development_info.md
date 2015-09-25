> [Home](home) > Contributing > Development info

---

# Architecture

To participate in FELIX you should first familiarise with its [Architecture](https://github.com/dana-i2cat/felix/wiki/Architecture): the software modules, its aim and the relationships among them.

# Folder distribution

## RO

* *Technical documentation*: ```modules/resource/orchestrator/doc/```
 * Status: to be added
* *Configuration files*: ```modules/resource/orchestrator/conf/```
* *Source files*: ```modules/resource/orchestrator/src/```
 * *Handler*: attends requests and dispatches them to the delegate
   * ```modules/resource/orchestrator/src/handler/geni/v3/```
 * *Delegate*: interacts between handler and underlying components (RMs or ROs)
   * ```modules/resource/orchestrator/src/delegate/geni/v3/```
 * *Utilities for RSpecs*: parsing and formatting of RSPec messages (advertisement, request, manifest) for the different resources managed by RO
   * ```modules/resource/orchestrator/utilities/rspecs/```
 * *Monitoring*: parses physical and slice topology into the proper format required by MS or MMS
   * ```modules/resource/orchestrator/src/monitoring/*_monitoring.py```
 * *DB*: manages the requests to the Mongo database
   * ```modules/resource/orchestrator/src/db/db_manager.py```
 * *Core*: common methods used by any other module within RO
   * ```modules/resource/orchestrator/src/core```
 * *Extensions*: common methods used by SFA and GENI by any other module within RO
   * ```modules/resource/orchestrator/src/extensions```
 * *Server*: modules to run the XMLRPC and REST APIs of the RO
   * ```modules/resource/orchestrator/src/server```