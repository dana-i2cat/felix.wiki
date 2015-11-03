> [Home](home) > Configuration > RO

---

_**Disclaimer:** The following configuration manual assumes that installation of the whole software has been done according to the installation manual._

## Configuration options

The configuration files are located under `modules/resource/orchestrator/conf`. There are two possible possible running modes for RO: Master RO (MRO) or RO. Configuration differs a little between them.

## Configuration for MRO

Some settings must be changed:

* `ro.conf`:
 * In section `[master_ro]`:
   * Set `mro_enabled = True`
 * In section `[monitoring]`:
   * Set `address` and `port` to proper values, pointing to MMS. Example: 127.0.0.1, 18448
* `flask.conf`:
 * In section `[general]`:
   * Set `host` and `port` to proper values, pointing to MRO. Example: 127.0.0.1, 18440

## Configuration for RO

The default settings files (`flask.conf`, `geniv3.conf`, `log.conf`, `ro.conf`) should be left in their original form.

### Configuration for monitoring

For each component, a _*.json.example_ file is provided for reference. Copy each of them and remove the "_example_", then fill with proper data.

```
cp crm.json.example crm.json
cp sdnrm.json.example sdnrm.json
cp serm.json.example serm.json
```

The result files `crm.json`, `sdnrm.json` and `serm.json` **must be filled with appropriate data** (e.g. "_organisationName_" replaced by your real organisation's name, etc) for an **RO** instance (that is, an instance running as RO, not  MRO). These are needed to monitor the physical devices (i.e. servers, OpenFlow switches, Stitching Entity switch) that are advertised through the RMs. 

# Adding managed RMs/ROs

The MRO and RO keep a list of peers (typically, ROs for MRO and RMs for RO). This list is used to steer the experimenter requests and also to peridically update the resources.

The data can be inserted either by the ``manage.py`` script or using the ``configure_rms.sh`` interactive script:

1. Using the interactive script:
  * ``cd modules/resource/orchestrator/deploy``
  * ``./configure_rms.sh``
    * There are four types of resources to choose from: _c_, _sdn_, _se_, _tn_, _ro_ (the latter one being used only in MRO):

    ```
# ./configure_rms.sh 
Configuring Resource Orchestrator...
Filling database with config entries...
Choose the RM to configure [c,sdn,se,tn,ro] (any other to quit):
    ```

1. Using directly the admin script:
  * ``cd modules/resource/orchestrator/src/admin/db``
  * You may add, delete or dump entries so that RO can communicate with your RMs:
    *  Syntax: ``python manage.py [add_route_entry|delete_route_entry|dump] [params]``
      * Parameters (only for add/delete):
        * ``$type`` can be one of _virtualisation_, _sdn_networking_, _stitching_entity_, _transport_network_ or _island\_ro_ (the latter one being used only in MRO)
        * ``$host_ip``, ``$host_port`` is the IP and port where the RM is listening
        * ``$protocol`` is usually _https_ or _http_
        * ``$am_type``, ``$am_version``, usually set to type _geni_ and version _3_
        * ``$endpoint`` URI where the API is exposed, e.g. _/xmlrpc/geni/3/_
        * Others: ``--user``, ``--password`` may be added iff needed to provide BasicAuth
    *  Adding entry:

      ```
      python manage.py add_route_entry -t "$type" -a "$host_ip" \
      -p "$host_port" --protocol "$protocol" --endpoint "$endpoint" \
      --am_type "$am_type" --am_version $am_version
      ```
    * Removing entry:

      ```
      python manage.py delete_route_entry -t "$type" -a "$host_ip" \
      -p "$host_port" --protocol "$protocol" --endpoint "$endpoint" \
      --am_type "$am_type" --am_version $am_version
      ```
    *  Dumping all entries:

      ```
      python manage.py dump
      ```

## SFA and GENI procedures

### Allowing requests to the SFA and GENIv3 interfaces

The last step for configuration relates to the management of the clients that are allowed to communicate against the GENIv3 API of the RO. As with C RM and SDN RM, RO requires to authorise the certificate of the clearinghouse that issues the credentials of the client you want to allow. Such certificate can be found in `~/.gcf/ch-cert.pem` in case you are using the GENI Control Framework and Clearinghouse.

_`Note1`: in the first stages of deployment, every FELIX island will use the same certificates (and respective keys) for ClearingHouse and user Alice. Request such certificates and place them in `~/.gcf/ch-cert.pem` (`~/.gcf/ch-key.pem`), `~/.gcf/trusted_roots/ch-cert.pem`, `~/.gcf/trusted_roots/CATedCACerts.pem` and `~/.gcf/alice-cert.pem` (`~/.gcf/alice-key.pem`), respectively. If using RMs that request to have a copy of the client or peer certificate to be trusted, place the Clearinghouse certificate under their respective folders (see below for RO)._

Enabling a specific peer is achieved in a simple step:

1. Add the certificate of the client's clearinghouse in the RO
  * Add it as a new `.gid` file (you pick the name) to the `trusted` folder.
    
    ```
    cp -p ~/.gcf/ch-cert.pem <path_to_ro>/modules/resource/orchestrator/cert/trusted/felix-<organisation>.gid
    ```
  * **Note**: ensure that this file is unique, i.e. not previously saved under other name or coincident
  * Restart the RO service