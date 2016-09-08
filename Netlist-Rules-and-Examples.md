# The Netlist

The MINT/netlist file is a plain text file that has the extension '.uf' (eg. device.uf).

**The basic structure of the netlist as follows:**

1. (Optional) Import the modules you will need to use in the design.
1. Declare the type of device and the device name.
1. (Optional) Instantiate the imported modules.
1. Declare each layer present in the device.
1. Within each layer declare the components and channels on that layer.
1. (Optional) Within each layer, set the position of the components in that layer.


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

## A Simple Device Tutorial

<video src="/CIDARLAB/mint/wiki/img/Netlist-Rules-and-Examples/Mint-Example.mp4" width="640" height="400" controls preload></video>

### Step 1 - Create a device

![Step 1](/CIDARLAB/mint/wiki/img/Netlist-Rules-and-Examples/0c.png)

### Step 2 - Create Ports and Cell Traps in the Flow Layer

![Step 2](/CIDARLAB/mint/wiki/img/Netlist-Rules-and-Examples/1c.png)

### Step 3 - Create channels to connect the components

![Step 1](/CIDARLAB/mint/wiki/img/Netlist-Rules-and-Examples/2c.png)

### Step 4 - Create a Port in the Control Layer

![Step 1](/CIDARLAB/mint/wiki/img/Netlist-Rules-and-Examples/3c.png)

### Step 5 - Create valves on the Flow Layer channels

![Step 1](/CIDARLAB/mint/wiki/img/Netlist-Rules-and-Examples/4c.png)

### Step 6 - Create a Net to connect all the Control Layer Channels

![Step 1](/CIDARLAB/mint/wiki/img/Netlist-Rules-and-Examples/5c.png)

## Specifying Fixed Positions

MINT allows the designer to fix the position of a component through the `SET` statement.

**Syntax**

`ufname SET X=INT Y=INT`