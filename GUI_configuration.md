> [Home](home) > Configuration > Expedient

---

_**Disclaimer:** The following configuration manual assumes that installation of the whole software has been done according to the installation manual._

## Configuration options

The configuration file is located at `expedient/src/python/expedient/clearinghouse/localsettings.py`.

###General parameters

| FLAG | Values | Comments |
|:-----------:|:------------:|:------------:|
| `ISLAND_NAME`       | String | Island/testbed name. Shown on the upper right corner of the Web frontend
| `SITE_DOMAIN`       | String | Expedient host domain name

###Root (Island Manager) account information
| FLAG | Values | Comments |
|:-----------:|:------------:|:------------:|
| `ROOT_USERNAME`       | String | Expedient's root username (**Note: this does not create a superuser account in Django. You will be requested to do that in the last step of the installation**)
| `ROOT_PASSWORD`       | String | Expedient's root password
| `ROOT_EMAIL`       | String | Expedient's root email. **This mail will be used to send notifications**

###Database parameters
| FLAG | Values | Comments |
|:-----------:|:------------:|:------------:|
| `DATABASE_USER`       | String | MySQL username
| `DATABASE_PASSWORD`       | String | MySQL password
| `DATABASE_HOST`       | String | MySQL host (e.g. 127.0.0.1)
| `DATABASE_NAME`       | String | Expedient database name.

###Clearinghouse parameters
| FLAG | Values | Comments |
|:-----------:|:------------:|:------------:|
| `ENABLE_CBAS`       | `True`/`False` | Enable use of CBAS in Expedient
| `CBAS_DEBUG`       | `True`/`False` | Enable debug level in logging
| `CBAS_HOST_IP`       | String | Host where CBAS is running (default: 127.0.0.1)
| `CBAS_HOST_PORT`       | String | Port where CBAS is running (default: 8008)
| `CBAS_HOST_NAME`       | String | Hostname where CBAS is running (default: cbas.localhost)

###LDAP support
| FLAG | Values | Comments |
|:-----------:|:------------:|:------------:|
| `ENABLE_LDAP_BACKEND`       | `True`/`False` | Enable LDAP Backend for user authentication in coexistance or not with the MySQL users. Requires `AUTH_LDAP_BIND_PASSWORD` and  `AUTH_LDAP_BIND_DN` to be correctly setup
| `AUTH_LDAP_BIND_PASSWORD`       | String | LDAP BIND DN password
| `AUTH_LDAP_BIND_DN`       | String | LDAP BIND DN. Example `AUTH_LDAP_BIND_DN="uid=changeme,ou=admins,dc=fp7-ofelia,dc=eu"`
| `LDAP_STORE_PROJECTS`       | `True`/`False` | Enable LDAP project member group storage (to be used for instance by VM pam_ldap.so module). **For FELIX (non-OFELIA) we recommend to set it to `False`**
| `ALLOW_LOCAL_REGISTRATION`       | `True`/`False` | Disables local (MySQL) user registration mechanism, usually to force users to use LDAP registration mechanisms and/or to temporally limit user registration.

##`ldapSettings.py` configuration options

When **setting your own LDAP server** you should also take a look to the [`defaultsettings/ldapSettings.py`](https://github.com/dana-i2cat/felix/blob/ocf/expedient/src/python/expedient/clearinghouse/defaultsettings/ldapSettings.py) file and update it accordingly. Some values are as follows:

| FLAG | Values | Comments |
|:-----------:|:------------:|:------------:|
| `AUTH_LDAP_SERVER_URI`       | String | The URI for your LDAP server. You may use a normal IP, a registered domain or use your own identifying string (setting the equivalence under `/etc/hosts`). Example: `AUTH_LDAP_SERVER_URI = "ldap://ldap.your-organization.eu:389"`
| `AUTH_LDAP_USER_SEARCH`       | LDAPSearch with DN | Triplet that defines: <ol><li>*LDAP path* (DN) to search within (e.g. "ou=users,dc=your-organization,dc=eu")</li><li>search scope</li><li>filter to look for each user (e.g. `"(uid=%(user)s)"`)</li></ol>


## GUI procedures

Login as `root` user to the frontend to perform administrative operations.

### Adding SDN RM (OpenFlow Aggregate Manager) in Expedient
Check SDN RM (Opt-in Manager) instance is up and running and configured as explained in [SDN RM configuration manual](SDNRM_Configuration).

Make sure SDN RM has connectivity with Flowvisor and that authentication between Flowvisor and SDN RM is correctly set before proceeding. If SDN RM is unable to contact Flowvisor, topology will not be imported into the GUI. Re-update the RM in Expedient to refresh/import the topology.

From Administration page in the Expedient Dashboard select the SDN RM (OpenFlow Aggregate) from the Aggregate Type list and click in Add Aggregate

Important parameters:
* _Username_: Clearinghouse user set in SDN RM (Opt-in Manager) in previous section
* _Password_: Clearinghouse password set in SDN RM (Opt-in Manager) in previous section
* _Server URL_: URL of the Opt-in Manager's XMLRPC interface. It should be `https://DOMAIN_NAME:PORT/xmlrpc/xmlrpc/`. Notice that `DOMAIN_NAME` can be an IP address as long as it matches the certificate's Common Name of the server where SDN RM (Opt-in Manager) is running.

### Adding C RM (Virtualization Aggregate Manager) in Expedient 

From Administration page in the Expedient Dashboard select C RM (Virtualization Aggregate) from the Aggregate Type list and click in Add Aggregate

Important parameters:
* _Username_: `ROOT_USERNAME` set in the C RM (VM Aggregate Manager) settings during installation
* _Password_: `ROOT_PASSWORD` set in the C RM (VM Aggregate Manager) settings during installation
* _Server URL_: URL of the VM Aggregate Manager's XMLRPC interface is exporting to the Expedient. It should be `https://DOMAIN_NAME:PORT/xmlrpc/plugin`. Notice that DOMAIN_NAME can be an IP address as long as it matches the certificate's Common Name of the server where C RM (VT AM) is running. Default port is 8445