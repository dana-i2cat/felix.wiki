#Installation guide

## Dependencies

### Linux Packages
* [Swig](http://www.swig.org/) (needed for the M2Crypto Python package)
* [MongoDB](mongodb.org) database running on the local host and default port
* Python-pip, Python-dev and Libffi-dev are required to install Python packages in next step
* Xmlsec1 is used to digitally sign XML documents 

### Python Packages
Python dependencies can then be installed using `pip install -r requirements.txt`.  

### Configurations

* Copy the following files and adjust the entries as required
    * The `deploy/config.json.example` to `deploy/config.json` 
    * The `deploy/registry.json.example` to `deploy/registry.json` 
    * The `deploy/supplementary_fields.json.example` to `deploy/supplimentary_fields.json` 
* Change CBAS host name in file `src/plugins/flaskrpcs/plugin.py` Line#19 under the config key `flask.cbas_hostname`
* Generate certificates by running script available at `test/creds/gen-certs.sh`. IMPORTANT: When asked for CBAS hostname/authority, provide the same input as you gave in above step
* Copy credentials to Expedient's FAPI credentials directory, i.e.,
   `cp test/creds/expedient* /opt/felix/ocf/expedient/src/python/expedient/clearinghouse/fapi/creds/`

## Run

Fire up the server via `python src/main.py` and install the packages which are not found. 

Note that sometimes the output is only given to the log in `log/eisoil.log`.

### Test drive

* You may run the `xx_tests.py` scripts in `test/unit` to make sure everything works fine.
* Now login to Expedient using username & password and download your certificate & private key available under `Account->Manage certificates`  
* Once you have certificate and private key downloaded, log out of Expedient and login again choosing certificate based login option.