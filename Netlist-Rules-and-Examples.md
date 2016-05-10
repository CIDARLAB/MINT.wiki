# The Netlist

The Mint/netlist file is a plain text file that has the extension '.uf' (eg. device.uf).

**The basic structure of the netlist as follows:**

1. (Optional) Import the modules you will need to use in the design.
1. Declare the type of device and the device name.
1. (Optional) Instantiate the imported modules.
1. Declare each layer present in the device.
1. Within each layer declare the components and channels on that layer.
1. (Optional) Within each layer, set the position of the components in that layer.

## Simple Device Tutorial

<video src="/CIDARLAB/mint/wiki/img/Netlist-Rules-and-Examples/Mint-Example.mp4" width="640" height="400" controls preload></video>

**Summary of the basic MINT device structure**

```
#Single Comments start with '#' symbol. There is no current support for multiline comments

IMPORT nameofdevicetoimport

DEVICE nameofthisdevice

nameofdevicetoimport instance1, instance2, .... ;

LAYER FLOW

...

END LAYER

LAYER CONTROL

...

END LAYER

```

