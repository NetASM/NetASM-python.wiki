In previous examples, we used a CLI or Mininet python API for specifying policies and installing flow rules in the NetASM switch. This time we will see how to do this using a POX controller. To enable POX to communicate with our switch, we have used the OpenFlow vendor extensions. The supported APIs are listed in the [`api.py`](https://github.com/NetASM/NetASM-python/blob/master/netasm/back_ends/soft_switch/api.py) file.

Here's an example of a simple table-based pass-through application written in POX, [code](https://github.com/NetASM/NetASM-python/blob/master/netasm/examples/controllers/pox/table_based_pass_through.py).

``` python
from pox.core import core
from pox.lib.util import dpidToStr

from netasm.netasm.core.common import ports_to_bitmap
from netasm.back_ends.soft_switch.api import OutMessage, InMessage, QueryMessage


log = core.getLogger()


def _handle_VendorIn(event):
    in_msg = InMessage(event.ofp)

    if in_msg.is_query_table_entry:
        print in_msg.table_name, in_msg.table_index, in_msg.table_entry
    elif in_msg.is_query_table_list:
        print in_msg.table_list


def _handle_ConnectionUp(event):
    msg = OutMessage()

    msg.set_policy("netasm.examples.netasm.controller_assisted.table_based_simple")
    event.connection.send(msg)

    msg.add_table_entry('match_table', 0,
                        {'eth_src': (0x000000000001, 0xFFFFFFFFFFFF)})
    event.connection.send(msg)
    msg.add_table_entry('params_table', 0,
                        {'outport_bitmap': ports_to_bitmap(2)})
    event.connection.send(msg)

    msg.add_table_entry('match_table', 1,
                        {'eth_src': (0x000000000002, 0xFFFFFFFFFFFF)})
    event.connection.send(msg)
    msg.add_table_entry('params_table', 1,
                        {'outport_bitmap': ports_to_bitmap(1)})
    event.connection.send(msg)

    msg = QueryMessage()

    msg.table_entry('match_table', 0)
    event.connection.send(msg)
    msg.table_entry('params_table', 0)
    event.connection.send(msg)

    msg.table_entry('match_table', 1)
    event.connection.send(msg)
    msg.table_entry('params_table', 1)
    event.connection.send(msg)

    msg.table_list()
    event.connection.send(msg)

    log.info("netasm.examples.netasm.controller_assisted.table_based_simple (pass through) for %s",
             dpidToStr(event.dpid))


def launch():
    core.openflow.addListenerByName("ConnectionUp", _handle_ConnectionUp)
    core.openflow.addListenerByName("VendorIn", _handle_VendorIn)

    log.info("netasm.examples.netasm.controller_assisted.table_based_simple (pass through) running.")
```

In the `_handle_ConnectionUp` function, we first specify the policy that we want the NetASM switch to implement. To do this, we create an `OutMessage()` object and then use its `set_policy()` function to specify the policy (for this example, we are using the [`table_based_simple`](https://github.com/NetASM/NetASM-python/blob/master/netasm/examples/netasm/controller_assisted/table_based_simple.py) policy). We then send the message to the switch using the `event.connection.send()` function.

``` python
    msg = OutMessage()

    msg.set_policy("netasm.examples.netasm.controller_assisted.table_based_simple")
    event.connection.send(msg)
```

Once the policy is installed, we then populate the tables using the `add_table_entry()` function. To find out the names of the tables, we can consult the NetASM policy.

``` python
    msg.add_table_entry('match_table', 0,
                        {'eth_src': (0x000000000001, 0xFFFFFFFFFFFF)})
    event.connection.send(msg)
    msg.add_table_entry('params_table', 0,
                        {'outport_bitmap': ports_to_bitmap(2)})
    event.connection.send(msg)
```

After the tables have been populated, for sanity check, we query the tables to read back the installed rules. For this, we create a `QueryMessage()` object and use its `table_entry()` function to query the table.

``` python
    msg.table_entry('match_table', 0)
    event.connection.send(msg)
    msg.table_entry('params_table', 0)
    event.connection.send(msg)
```

The results of the query are received back as a `VendorIn` event. We have registered the `_handle_VendorIn()` function for processing these events. Inside this function, we create an `InMessage` object using the `event.ofp` argument. We then check if the message is a query message (e.g., `is_query_table_entry`), if so, we print the results.

``` python
    in_msg = InMessage(event.ofp)

    if in_msg.is_query_table_entry:
        print in_msg.table_name, in_msg.table_index, in_msg.table_entry
```

