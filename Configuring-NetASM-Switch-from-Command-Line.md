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
$ sudopy ./pox/pox.py --no-openflow datapaths.ctl --cmd=show
```

This will show the list of current ports assigned to the switch. At this moment, we haven't assigned any ports, so the list will be empty.

``` bash
POX 0.2.0 (carp) / Copyright 2011-2013 James McCauley, et al.
INFO:ctl:Switch sw1
```

Now, assign ports to the switch.

``` bash
$ sudopy ./pox/pox.py --no-openflow datapaths.ctl --cmd="add-port veth1"
$ sudopy ./pox/pox.py --no-openflow datapaths.ctl --cmd="add-port veth3"
$ sudopy ./pox/pox.py --no-openflow datapaths.ctl --cmd="add-port veth5"
```

If we run the `show` command again, we will see the following output.

``` bash
POX 0.2.0 (carp) / Copyright 2011-2013 James McCauley, et al.
INFO:ctl:Switch sw1
   1 veth1
   2 veth3
   3 veth5
```

Now, let's specify the `table_based_simple` policy to the switch.

``` bash
$ sudopy ./pox/pox.py --no-openflow datapaths.ctl --cmd="set-policy sw1 netasm.examples.netasm.controller_assisted.table_based_simple"
```

> Note: we used the `set-policy` option for specifying the policy to the switch. However, `set-policy` also requires the switch name that you want to set the policy for. In our case, it was `sw1`. You can find the name of your switch using the `show` command, above.

Running `show` command this time we show the current policy installed on the switch.

``` bash
INFO:ctl:Switch sw1 (netasm.examples.netasm.controller_assisted.table_based_simple)
   1 veth1
   2 veth3
   3 veth5
```

Once, the switch is setup and policy is installed, we have to install flow rules to actually enable the packets to pass through the switch. We will do this using the `add-table-entry` option provided by the `ctl` utility.

Let's install the following rule. 

* `00:00:00:00:00:01 --> port 2 # forward all traffic from ethernet source 00:00:00:00:00:01 to port 2`

``` bash
$ ./pox/pox.py --no-openflow datapaths.ctl --cmd="add-table-entry sw1 match_table 0 {'eth_src':(0x000000000001,0xFFFFFFFFFFFF)}"
$ ./pox/pox.py --no-openflow datapaths.ctl --cmd="add-table-entry sw1 params_table 0 {'outport_bitmap':2}"
```

> Note: outport is a bitmap, so, specifying the value 2 actually means 10 (in bits). Where bit:1, if set, send a packet to port 2. Also, when writing flow rules like this `{'eth_src':(0x000000000001,0xFFFFFFFFFFFF)}`, there shouldn't be any space in there, otherwise, it will cause an error.
