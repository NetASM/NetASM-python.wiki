NetASM's python runtime is implemented as a user-switch datapath using POX's switching capabilities. For more information on using POX as a switch, visit [here](http://www.noxrepo.org/2013/06/pox-switch/).

In this tutorial, we will learn how to use NetASM datapath in a standalone mode. To run the datapath, type the following in the command line window:

``` bash
sudopy python ~/pox/pox.py --no-openflow netasm.back_ends.soft_switch.datapath --policy="netasm.examples.netasm.standalone.hub" --standalone
```

This will start the NetASM datapath using a `Hub` policy. Here's more information on what different part of the above command means:

* `sudopy` is used to pass on the `PYTHONPATH` variable into the root environment. Needed for locating new python files like `~/netasm` codebase.
* `python ~/pox/pox.py --no-openflow` runs POX without OpenFlow. As, the control channel is now provided by the NetASM datapath.
* `netasm.back_ends.soft_switch.datapath` is the actual NetASM user-switch datapath.
* `--policy="netasm.examples.netasm.standalone.hub"` is the policy (or NetASM program) that will be used by the datapath.
* `--standalone` runs the datapath without any control channel (or controller) support.





