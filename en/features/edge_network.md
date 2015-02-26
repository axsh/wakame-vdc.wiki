# Edge Network

### OpenVNet

OpenVNet is a virtual network toolkit based on OpenFlow 1.3. This guide helps you setup OpenVNet as a solution for Wakame-vdc's edge networking. Here we suppose that the installation of Wakame-vdc and OpenVNet has already been done.

### Configuration

* dcmgr.conf

Add openvnet feature flag. This parameter make dcmgr and collector to be able to communicate to vnmgr over zeromq.

```
features {
  openvnet true
}
```

* hva.conf

Enable openvnet as edge networking in hva. Since OpenVNet uses Open vSwitch as an OpenFlow software switch, this parameter will be used to attach the vnics to the Open vSwitch's datapaths.

```
config.edge_networking = 'openvnet'
```

Check if dc_network is set for vnet.

```
dc_network('vnet') {
  bridge_type 'ovs'
  interface 'eth0'
  bridge 'br0'
}
```

* vnmgr.conf

Install vdc_vnet_plugin to vnmgr. This plugin is necessary in order for vnmgr to receive data sent by vnmgr and collector over zeromq.

```
plugins [:vdc_vnet_plugin]
```

After edit the config files, restart those agents.
