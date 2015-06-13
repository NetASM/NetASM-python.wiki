The NetASM Switch can also be used with Mininet. For this, we provided a new `node` class for Mininet called `NetASMSwitch`. When using Mininet Python APIs, you can use this to specify the switch type. Here's an example of a single switch topology in Mininet using NetASMSwitch.

``` python
from mininet.node import RemoteController
from mininet.net import Mininet, CLI
from mininet.topo import SingleSwitchTopo
from mininet.log import setLogLevel
from netasm.back_ends.soft_switch.mininet.node import NetASMSwitch


def test():
    ports = 2
    topo = SingleSwitchTopo(2)

    NetASMSwitch.CTL_ADDRESS = "127.0.0.1"
    NetASMSwitch.CTL_PORT = 7791

    net = Mininet(topo, switch=NetASMSwitch, autoSetMacs=True, controller=lambda name: RemoteController(name))

    

    NetASMSwitch.start_datapath(net.switches, address="127.0.0.1", port=6633)
    net.start()

    net.pingAll()

    net.stop()
    NetASMSwitch.stop_datapath()
```

You can find the actual code, [here](https://github.com/NetASM/NetASM-python/blob/master/netasm/examples/back_ends/soft_switch/mininet/single_switch.py).

We can run this 




