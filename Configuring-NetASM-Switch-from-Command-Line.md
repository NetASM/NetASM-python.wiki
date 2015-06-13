Now, we we will learn how to configure a NetASM Switch using a command line utility called `ctl`. Uinsg this utility, we can configure various aspects of the NetASM switch like:


* Specifying a new policy
* Adding/Deleting/Querying switch ports
* Adding/Deleting/Querying entries from a table (if present in the specified policy)

Complete list of options is provided in the Appendix, below.

This time we will use a new policy (or NetASM program) called [`table_based_simple`](https://github.com/NetASM/NetASM-python/blob/master/netasm/examples/netasm/controller_assisted/table_based_simple.py). It's a very cutdown version of OpenFlow 1.0. This policy has two tables called `match` and `params`. `match` table is used to match against a single ethernet filed (`eth_src`). The `params` table is used to read the parameters. In this case, we only have one parameter to read in order to decide which port to send the packet to (i.e., `outport_bitmap`). 

We will run the NetASM datapath in standalone mode without specifying any policy or ports. We will do so using the `ctl` utility.

``` bash
$ sudopy python /home/vagrant/pox/pox.py --no-openflow netasm.back_ends.soft_switch.datapath --ctl_port --standalone
```

> Note: this time we are specifying a new argument `--ctl_port`. This enables the switch to receive commands from the `ctl` utility. The default port value is `7791`. However, you can change this value using `--ctl_port=<port>`.

In a new terminal, run the following command.

``` bash
$ ./pox/pox.py --no-openflow datapaths.ctl --cmd=show
```

This will show the list of current ports assigned to the switch. At this moment, we haven't assigned any ports, so the list will be empty.

``` bash
POX 0.2.0 (carp) / Copyright 2011-2013 James McCauley, et al.
INFO:ctl:Switch sw1
```

Now, assign ports to the switch.

``` bash
$ ./pox/pox.py --no-openflow datapaths.ctl --cmd="add-port veth1"
$ ./pox/pox.py --no-openflow datapaths.ctl --cmd="add-port veth3"
$ ./pox/pox.py --no-openflow datapaths.ctl --cmd="add-port veth5"
```

If we run the `show` command again, we will see the following output.

``` bash
POX 0.2.0 (carp) / Copyright 2011-2013 James McCauley, et al.
INFO:ctl:Switch sw1
   1 veth1
   2 veth3
   3 veth5
```



