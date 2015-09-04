#Installation guide

## Source code
C-BAS source code is available [here](https://github.com/EICT/C-BAS.git) for download. 

## Dependencies

### Linux packages
* [`swig`](http://www.swig.org/) (needed for the M2Crypto Python package)
* [`mongodb`](mongodb.org) (database running on the local host and default port)
* `python-pip`, `python-dev` and `libffi-dev` (required to install Python packages in the next step)
* `xmlsec1` (used to digitally sign XML documents)

For Debian and Ubuntu distributions following command should install above packages

`apt-get install swig mongodb python-pip python-dev libffi-dev xmlsec1 git`

### Python packages
Python dependencies can then be installed using `pip install -r requirements.txt`.  

### Configuration

* Copy the following files and adjust the entries as required
    * The `deploy/config.json.example` to `deploy/config.json` 
    * The `deploy/registry.json.example` to `deploy/registry.json` 
    * The `deploy/supplementary_fields.json.example` to `deploy/supplimentary_fields.json` 
* Change C-BAS host name 
   * In Expedient's `localsettings.py` file (see [Clearinghouse parameters in Expedient](https://github.com/dana-i2cat/felix/wiki/GUI_configuration#clearinghouse-parameters))
* Generate certificates by running script available at `test/creds/gen-certs.sh`.

   ```
# Move to path where C-BAS is installed
cd /opt/felix/cbas
# Run script from there
sh test/creds/gen-certs.sh
   ```
    **IMPORTANT**: When asked for CBAS hostname/authority, provide the same input as you gave in above step
* Copy credentials to Expedient's FAPI credentials directory, i.e.

   ```
# Move to path where C-BAS is installed
cd /opt/felix/cbas
# Copy newly generated credentials
cp test/creds/expedient* /opt/felix/ocf/expedient/src/python/expedient/clearinghouse/fapi/creds/
   ```

## Run

Fire up the server via `python src/main.py` and install the packages which are not found.

Note that sometimes the output is only given to the log in `log/eisoil.log`.

### Test drive

* You may run the `xx_tests.py` scripts under the `test/unit` folder to make sure everything works fine.

    **NOTE**: Some tests can only be successfully ran once. If some tests fail, delete the `ohouse` database inside mongo and run the test again.

   ```
# Access MongoDB
mongo
# Set into proper database
>>> use ohouse
# Delete database
>>> db.dropDatabase()
   ```

* Now login to Expedient using username & password and download your certificate & private key available under the "*Account > Manage certificates*" section.
* Once you have the certificate and private key downloaded, log out of Expedient and log in again choosing the "*Certificate-based login*" option.

## Additional configuration
* After running the CBAS server, you may wish to configure the CBAS standalone server (e.g. its listening port).

   ```
# Move to path where C-BAS is installed
cd /opt/felix/cbas
# Copy root and cert key into the root path
cp admin/*pem .
# Fire the configuration client and modify keys according
# to your setup (e.g. [04] flask.app_port)
python admin/config_client.py --interactive
   ```

## C-BAS Admin Tool
In order to facilitate administrative tasks for C-BAS, a Java based application has been provided [here](https://github.com/EICT/C-BAS/wiki/Admin-Tool)

## Troubleshooting

#### Invalid URN and HRN shown in _Account/Manage certificates_ (Expedient)

* Stop C-BAS, remove every database file under `deploy` folder and re-run the server:

   ```
# Move to path where C-BAS is installed
cd /opt/felix/cbas
# Remove every .db file under deploy/
rm deploy/*.db
   ```