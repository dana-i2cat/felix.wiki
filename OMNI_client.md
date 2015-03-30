> [Home](home) > Experimenting > Testing with OMNI client

---

This page describes how to test some of the FELIX modules (RO, RMs) using the OMNI client.

## Quick introduction to OMNI

[OMNI](http://trac.gpolab.bbn.com/gcf/wiki/Omni) is a command-line interface that is part of the [GENI Control Framework](http://trac.gpolab.bbn.com/gcf/wiki). This tool allows reserving resources at GENI aggregate managers.

## Requirements

For OMNI being able to contact a given RM, **1)** the GCF (GENI Control Framework) must be installed and properly configured and **2)** if you do not have a specific Clearinghouse running in your environment (and thus properly configured in the configuration files needed for the previous step), the GCF Clearinghouse must be running.

### Setting up

Download the latest GENI Control Framework source from the [website](http://trac.gpolab.bbn.com/gcf/wiki/Omni) and [configure](http://trac.gpolab.bbn.com/gcf/wiki/OmniConfigure/Manual) it carefully. After that, you will be able to send requests against the GENI APIs of the FELIX RMs as follows.

Also, take care to change `$am_address/$endpoint` by:

1. `$am_address`: the URI of each FELIX RM. This information is known to each Island Administrator
1. `$endpoint`: path where the RM's GENIv3 server runs:
 * RO, CRM, SDNRM, SERM: `/xmlrpc/geni/3/`
 * TNRM: `/` (eiSoil-based RMs)

## Running

### Running the Clearinghouse

The GENI Clearinghouse will have a pair of keys (typically located under `~/.gcf`) that must be accepted by the target server (if you are experiencing credentials problems, see the corresponding sections in the wiki page of each RM to know how to place the Clearinghouse keys into their respective *trusted_roots* folders).

To run the GCF CH, all you need to do is move to the folder where you placed the source and run the proper server:

```
carolina@deployment:~$ cd /opt/geni/gcf-2.8
carolina@deployment:/opt/geni/gcf-2.8$ python src/gcf-ch.py
```

The following output will appear:
```
INFO:cred-verifier:Will accept credentials signed by any of 1 root certs found in /home/carolina/.gcf/trusted_roots: ['/home/carolina/.gcf/trusted_roots/ch-cert.pem']
INFO:gcf-ch:Registering AM urn:publicid:IDN+geni:gpo:gcf:am1+authority+am at http://localhost:8001
INFO:cred-verifier:Adding trusted cert file ch-cert.pem
INFO:cred-verifier:Combined dir of 1 trusted certs /home/carolina/.gcf/trusted_roots into file /home/carolina/.gcf/trusted_roots/CATedCACerts.pem for Python SSL support
INFO:gcf-ch:GENI CH Listening on port 8000...
```

Upon receiving a request (whose target is any RM), the CH should generate or return a valid credential; for which there will be a new line in the console.

### OMNI commands

The following are typical calls using the GENIv3 API to contact RO, CRM, SDNRM or SERM:

```
# Retrieve version and meta information of the RM
python src/omni.py -o -a $am_address/xmlrpc/geni/3/ -V 3 --debug \
                   getversion

# Retrieve list of resources provided by the RM
# (e.g. servers for CRM/VTAM, switches for SDNRM/OFAM)
python src/omni.py -o -a $am_address/xmlrpc/geni/3/ -V 3 --debug \
                   --no-compress listresources

# Retrieve contents (slivers) belonging to a given slice
python src/omni.py -o -a $am_address/xmlrpc/geni/3/ -V 3 --debug \
                   describe slicename

# Reserve/Allocate resources within a slice.
# (Parameter "--end-time" optional)
python src/omni.py -o -a $am_address/xmlrpc/geni/3/ -V 3 --debug \
                   allocate slicename rspec-req.xml \
                   --end-time=2014-04-12T23:20:50.52Z

# Renew time where reserved/allocated resources are kept from 
# other users
python src/omni.py -o -a $am_address/xmlrpc/geni/3/ -V 3 --debug \
                   renew slicename 2013-02-07T15:00:50.52Z

# Provision the resources previously allocated
# (Parameter "--end-time" optional)
python src/omni.py -o -a $am_address/xmlrpc/geni/3/ -V 3 --debug \
                   provision slicename \
                   --end-time=2014-04-12T23:20:50.52Z

# Retrieve status of a given slice
python src/omni.py -o -a $am_address/xmlrpc/geni/3/ -V 3 --debug \
                   status slicename

# Perform action over a resource or sliver
# Actions are usually: [geni_start | geni_stop | geni_restart]
python src/omni.py -o -a $am_address/xmlrpc/geni/3/ -V 3 --debug \
                   performoperationalaction slicename geni_start

# Delete a given slice and all its contents
python src/omni.py -o -a $am_address/xmlrpc/geni/3/ -V 3 --debug \
                   delete slicename

# Shut down a given slice and all its contents
# Intended for admin/operator use only
python src/omni.py -o -a $am_address/xmlrpc/geni/3/ -V 3 --debug \
                   shutdown slicename
```

If everything is working properly you should see something like this (e.g. output for *Allocate*):

```
Result Summary: Slice urn:publicid:IDN+geni:gpo:gcf+slice+slicename expires in <= 3 hours on ... UTC
Saved allocation of slivers in slice urn:publicid:IDN+geni:gpo:gcf+slice+slicename at AM $am_address/xmlrpc/geni/3/ to file slicename-allocate-$am_address/xmlrpc/geni/3/.json. 
All slivers expire on: ... 
```

### Sample RSpecs

When calling to a specific RM, the following RSpecs (XML-based data models) can be used as the *rspec-req.xml* input file for requesting resources (through the *Allocate* method):

#### CRM/VTAM

There are several tags to be customised to fit the parameters of the desired RMs:
* **node**
 * `client_id`: Name of the VM to be used (should be unique per island/domain).
 * `component_id`, `component_manager_id`: Correspond to the URNs of the desired virtualisation server and its authority, respectively.
* **sliver_type**: If you use an extended version of the CRM that uses the information contained within this tag, you should request specific examples on the accepted values to use.
 * `name`: Type of virtualisation technique.
 * **emulab:xen**
   * `cores`, `ram`, `disk`: Accepted values/configurations for which VMs are provided.
 * **disk_image**
   * `name`: URN that defines a specific configuration/flavour/template for the VM.

```
<?xml version="1.0" encoding="UTF-8"?>
<rspec  xmlns="http://www.geni.net/resources/rspec/3"
        xmlns:xs="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:emulab="http://www.protogeni.net/resources/rspec/ext/emulab/1"
        xs:schemaLocation="http://www.geni.net/resources/rspec/3/request.xsd"
        type="request">
  <node client_id="VerdaguerFELIXTestNo812783" component_id="urn:publicid:IDN+ocf:i2cat:vtam+node+Verdaguer" component_manager_id="urn:publicid:IDN+ocf:i2cat:vtam+authority+cm" exclusive="true">
      <sliver_type name="emulab-xen">
        <emulab:xen cores="3" ram="1024" disk="10"/>
        <disk_image name="urn:publicid:IDN+wall2.ilabt.iminds.be+image+emulab-ops//DEB60_64-VLAN"/>
     </sliver_type>
  </node>
</rspec>
```

#### SDNRM/OFAM

Several tags here as well to be customised to fit the parameters of the desired RMs:
* **openflow:sliver**
  * `email`, `description`: Use your e-mail and the description of the slice.
 * **openflow:controller**
  * `url`: Proper URL and port corresponding to your (already existing) controller VM.
  * `component_id`, `component_manager_id`: Correspond to the URNs of the desired virtualisation server and its authority, respectively.
 * **openflow:group**
  * `name`: Fill with any name, to be used later on in the *openflow:match* section.
* **openflow:datapath**
 * `component_id`, `dpid`, `component_manager_id`: Correspond to the URNs of the desired datapath/switch, the datapath itself and the datapath authority, respectively.
* **openflow:port**
 * `name`, `num`: Name and number of each port selected for the flowspace.
* **openflow:match**
 * `name`: Use the same as in *openflow:group* section.
 * **openflow:packet**: Select your matching conditions. [Find some examples here](http://groups.geni.net/geni/wiki/HowTo/WriteOFv3Rspecs#WritingOpenFlowv3requestrspecs) - however, stick as much as possible to the structure of this sample RSpec.

```
<rspec  xmlns="http://www.geni.net/resources/rspec/3"
        xmlns:xs="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:openflow="http://www.geni.net/resources/rspec/ext/openflow/3"
        xs:schemaLocation="http://www.geni.net/resources/rspec/3/request.xsd http://www.geni.net/resources/rspec/ext/openflow/3/of-resv.xsd"
        type="request">
    <openflow:sliver email="a@b.com" description="OF request example">
        <openflow:controller url="tcp:10.216.12.134:6633" type="primary"/>
        <openflow:group name="fs1">
            <openflow:datapath component_id="urn:publicid:IDN+openflow:ocf:i2cat:ofam+datapath+00:10:00:00:00:00:00:01" component_manager_id="urn:publicid:IDN+openflow:ocf:i2cat:ofam+authority+cm" dpid="00:10:00:00:00:00:00:01">
                <openflow:port name="GBE0/3" num="3"/>
                <openflow:port name="GBE0/12" num="12"/>
            </openflow:datapath>
            <openflow:datapath component_id="urn:publicid:IDN+openflow:ocf:i2cat:ofam+datapath+00:10:00:00:00:00:00:03" component_manager_id="urn:publicid:IDN+openflow:ocf:i2cat:ofam+authority+cm" dpid="00:10:00:00:00:00:00:03">
                <openflow:port name="GBE0/1" num="1"/>
                <openflow:port name="GBE0/12" num="12"/>
            </openflow:datapath>
        </openflow:group>
        <openflow:match>
            <openflow:use-group name="fs1" />
            <openflow:packet>
              <openflow:dl_type value="0x801" />
               <openflow:nw_dst value="10.1.1.0/24" />
               <openflow:nw_proto value="6, 17" />
               <openflow:tp_dst value="80, 81" />
               <openflow:dl_vlan value="890,900" />
            </openflow:packet>
       </openflow:match>
    </openflow:sliver>
</rspec>
```

#### SERM

```
<?xml version="1.0" encoding="UTF-8"?>
<rspec  xmlns="http://www.geni.net/resources/rspec/3"
        xmlns:xs="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:openflow="http://www.geni.net/resources/rspec/ext/openflow/3"
        xmlns:sharedvlan="http://www.geni.net/resources/rspec/ext/shared-vlan/1"
        xmlns:stitch="http://hpn.east.isi.edu/rspec/ext/stitch/0.1"
        xs:schemaLocation="http://hpn.east.isi.edu/rspec/ext/stitch/0.1/stitch-schema.xsd
            http://www.geni.net/resources/rspec/3/request.xsd
            http://www.geni.net/resources/rspec/ext/shared-vlan/1/request.xsd
            http://www.geni.net/resources/rspec/ext/openflow/3/of-resv.xsd"
        type="request">
    <node client_id="urn:publicid:aist-se1"
          component_manager_id="urn:publicid:IDN+AIST+authority+serm">
        <interface client_id="urn:publicid:aist-se1:1">
            <sharedvlan:link_shared_vlan name="urn:publicid:aist-se1:1+vlan"
                                         vlantag="2000"/>
        </interface>
        <interface client_id="urn:publicid:aist-se1:2">
            <sharedvlan:link_shared_vlan name="urn:publicid:aist-se1:2+vlan"
                                         vlantag="1000"/>
        </interface>
    </node>

    <link client_id="urn:publicid:aist-se1:1-2">
        <component_manager name="urn:publicid:IDN+AIST+authority+serm"/>
        <link_type name="urn:felix+vlan_trans"/>
        <interface_ref client_id="urn:publicid:aist-se1:1"/>
        <interface_ref client_id="urn:publicid:aist-se1:2"/>
    </link>
</rspec>
```

#### TNRM

```
<?xml version="1.1" encoding="UTF-8"?>
<rspec type="request"
       xmlns="http://www.geni.net/resources/rspec/3"
       xmlns:sharedvlan="http://www.geni.net/resources/rspec/ext/shared-vlan/1"
       xmlns:xs="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:stitch="http://hpn.east.isi.edu/rspec/ext/stitch/0.1/"
       xs:schemaLocation="http://hpn.east.isi.edu/rspec/ext/stitch/0.1/
            http://hpn.east.isi.edu/rspec/ext/stitch/0.1/stitch-schema.xsd
            http://www.geni.net/resources/rspec/3/request.xsd
            http://www.geni.net/resources/rspec/ext/shared-vlan/1/request.xsd">

  <node client_id="urn:publicid:tn-network1:" component_manager_id="urn:publicid:IDN+NSI+authority+tnrm">
    <interface client_id="urn:publicid:tn:aist:network1+urn:ogf:network:aist:network1:stp1">
      <sharedvlan:link_shared_vlan name="urn:publicid:tn:aist:network1+urn:ogf:network:aist:network1:stp1+vlan" vlantag="1785"/>
    </interface>
    <interface client_id="urn:publicid:tn:xxx:network1+urn:felix:xxx-stp1"/>
    <interface client_id="urn:publicid:tn:yyy:network1+urn:felix:yyy-stp2"/>
    <interface client_id="urn:publicid:tn:i2cat:network1+urn:felix:i2cat-stp2">
      <sharedvlan:link_shared_vlan name="urn:publicid:tn:i2cat:network1+urn:felix:i2cat-stp2+vlan" vlantag="1785"/>
    </interface>
  </node>
  <link client_id="urn:publicid:tn:network1:link">
    <component_manager name="urn:publicid:IDN+NSI+authority+tnrm"/>
    <interface_ref client_id="urn:publicid:tn:aist:network1+urn:ogf:network:aist:network1:stp1"/>
    <interface_ref client_id="urn:publicid:tn:xxx:network1+urn:felix:xxx-stp1"/>
    <interface_ref client_id="urn:publicid:tn:yyy:network1+urn:felix:yyy-stp2"/>
    <interface_ref client_id="urn:publicid:tn:i2cat:network1+urn:felix:i2cat-stp2"/>
  </link>
</rspec>
```