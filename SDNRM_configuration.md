> [Home](home) > Configuration > SDN RM

---

_**Disclaimer:** The following configuration manual assumes that installation of the whole software has been done according to the installation manual._

## Configuration options

The configuration file is located at `optin_manager/src/python/openflow/optin_manager/localsettings.py`.

### General parameters

| FLAG | Values | Comments |
|:-----------|------------:|:------------:|
| `SITE_DOMAIN`       | String | SDN RM (Opt-in) host domain name

### Root (Island Manager) account information
| FLAG | Values | Comments |
|:-----------|------------:|:------------:|
| `ROOT_USERNAME`       | String | SDN RM (Opt-in)'s root username (**Note: this does not create a superuser account in Django. You will be requested to do that in the last step of the installation**)
| `ROOT_PASSWORD`       | String | SDN RM (Opt-in)'s root password
| `ROOT_EMAIL`       | String | SDN RM (Opt-in)'s root email. **This mail will be used to send notifications**

### Database parameters
| FLAG | Values | Comments |
|:-----------|------------:|:------------:|
| `DATABASE_USER`       | String | MySQL username
| `DATABASE_PASSWORD`       | String | MySQL password
| `DATABASE_HOST`       | String | MySQL host (e.g. 127.0.0.1)
| `DATABASE_NAME`       | String | Opt-in database name.

## GUI procedures

### Configuring connections and authorisation
From the Manage Website button two actions should be performed:

1. Set Clearinghouse: This sets the username/password which the Clearinghouse (Expedient) will use to authenticate against Opt-in Manager when it uses the XMLRPC interface. Just set:
   * _Username_
   * _Password_

  Remember the previous data to set the username and password for the RM in Expedient

2. Set FlowVisor: This sets the parameters required to communicate with the FlowVisor:
  * _FV Name_: Name to identify this FlowVisor instance.
  * _Username_: Username to use to access the FlowVisor (set during FlowVisor installation)
  * _Password_: Password to use to access the FlowVisor (set during FlowVisor installation)
  * _Server URL_: URL of the FlowVisor's XMLRPC interface. It should be `https://DOMAIN_NAME:PORT/xmlrpc/`, default port is 8080. Notice that `DOMAIN_NAME` can be an IP address as long as it matches the certificate's Common Name of the server where FlowVisor is running.
  * _Verify Certificates?_: Do not set.

### Handling Expedient Flowspace requests

If properly configured, SDN RM (Opt-in manager) will send an email to the root email once a new request comes from the Expedient.

#### Automatically

Starting from release 0.8, SDN RM (Opt-in manager) be configured to:

1. Automatically negotiate a VLAN for slices that span several domains
1. Automatically approve FlowSpace requests

To get to the options, go to _Manage Website_ > _Auto-Approve Settings_. Once in the page, choose "_Approve all requests_" in the dropdown list and check one or both "_Grant VLANs automatically_" and "_Approve Flowspace automatically_".
  * _Grant VLANs automatically_: automatically establishes a connection against other OF AMs involved in the experiment. 
  * _Approve Flowspace automatically_: <u>in conjunction with the previous option</u> it allows to automatically approve the FlowSpace at the island

#### Manually

If the automatic approval has not been enabled on the island, FlowSpace requests must be handled manually. Requests coming from Expedient do **NOT** appear on the "Request list". To see them you have to go to _Administrate Flowspace_ > _Add rule_.

## SFA and GENI procedures

### Setting the URN for your island

In order to advertise the resources of your island in an appropriate manner, you should change the `HRN` setting in the file `optin_manager/src/python/openflow/optin_manager/geni/v3/settings/optin.py` as follows:
```
HRN = ocf.<your_organization_name_in_lowercase> # Example: ocf.i2cat
```
Finally, restart Apache.
If you have RO deployed in your island and at least run once, you should delete the SDNRM resources inside RO's database. In a console, write the following:

```
mongo
> use felix_ro
> db.resource.of.node.drop()
> db.resource.of.link.drop()
> exit
```

After that, and assuming that [[CRM resources are deleted|CRM_configuration#setting-the-urn-for-your-island]] as well, you may restart the RO.

### Allowing requests to the SFA and GENIv3 interfaces

The last step for configuration relates to the management of the clients that are allowed to communicate against the GENIv3 API of your resource managers (RMs). Both SDN RM and C RM require to authorise the certificate of the clearinghouse that issues the credentials of the client you want to allow. Such certificate can be found in `~/.gcf/ch-cert.pem` in case you are using the GENI Control Framework and Clearinghouse. 

_`Note1`: in the first stages of deployment, every FELIX island will use the same certificates (and respective keys) for ClearingHouse and user Alice. Request such certificates and place them in `~/.gcf/ch-cert.pem` (`~/.gcf/ch-key.pem`), `~/.gcf/trusted_roots/ch-cert.pem`, `~/.gcf/trusted_roots/CATedCACerts.pem` and `~/.gcf/alice-cert.pem` (`~/.gcf/alice-key.pem`), respectively. If using RMs that request to have a copy of the client or peer certificate to be trusted, place the Clearinghouse certificate under their respective folders (see below for SDN RM)._

Enabling a specific peer is achieved in two steps:

1. Add the certificate of the client's clearinghouse in the RM
  * Add it as a new `.gid` file (you pick the name) to the `trusted_roots` folder:
    
    ```
    cp -p ~/.gcf/ch-cert.pem <path_to_felix_stack>/optin_manager/src/python/openflow/optin_manager/geni/v3/trusted_roots/felix-<organisation>.gid
    ```
  * **Note**: ensure that this file is unique, i.e. not previously saved under other name or coincident
1. Append the certificate of the client's clearinghouse in the Apache SSL 
  * Append it to the end of the `/etc/apache2/ssl.crt/ca_clients.crt` file
  * Restart Apache