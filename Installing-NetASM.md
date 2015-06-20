## Installing a NetASM Virtual Machine with Vagrant

You can use `vagrant` to quickly spin up a VM. [`Vagrantfile`](https://github.com/NetASM/NetASM-python/blob/master/Vagrantfile) and [provision scripts](https://github.com/NetASM/NetASM-python/tree/master/setup) are provided in the Github repository.

* Starting the VM
``` bash
$ cd "<repository's root directory>"
$ vagrant up
```

* Logging in to the VM
``` bash
$ cd "<repository's root directory>"
$ vagrant ssh
```

For more information on how to use `vagrant`, visit https://docs.vagrantup.com.

### OR

## Manual Installation (Virtual Machine or Native Install)

Instructions for creating a NetASM VM using VirtualBox

* Download Ubuntu Server 14.04.2 LTS image from http://www.ubuntu.com/download/server

* To boot and log in to the VM, follow the "Boot VM" and "Log in to VM" instructions at http://mininet.org/vm-setup-notes/

* Update the VirtualBox 
    ``` bash
    $ sudo apt-get update
    ```

* Install essentials
    ``` bash
    $ sudo apt-get install -y ssh git

    $ sudo apt-get install -y build-essential autoconf automake graphviz libtool vim
    $ sudo apt-get install -y python-all python-qt4 python-dev python-twisted-conch python-pip python-sphinx
    $ sudo apt-get install -y libpcap-dev

    $ sudo pip install alabaster psutil bitstring
    ```

* Clone Mininet
    ``` bash
    $ cd ~/
    $ git clone git://github.com/mininet/mininet
    ```

* Install Mininet
    ``` bash 
    $ sudo ~/mininet/util/install.sh -a
    ```

* Add Mininet to PATH and PYTHONPATH environment variables
    ``` bash
    $ echo 'export PATH=$PATH:$HOME/mininet' >> ~/.profile
    $ echo 'export PYTHONPATH=$PYTHONPATH:$HOME/mininet' >> ~/.profile
    ```

* Apply patch for POX
    ``` bash
    $ cd ~/pox
    $ sudo git remote add netasm-patch https://github.com/PrincetonUniversity/pox
    $ sudo git pull netasm-patch carp
    ```

* Install pxpcap
    ``` bash
    $ cd ~/pox/pox/lib/pxpcap/pxpcap_c/ 
    $ sudo ./build_linux
    ```

* Add POX to PATH and PYTHONPATH environment variables
    ``` bash
    $ echo 'export PATH=$PATH:$HOME/pox' >> ~/.profile
    $ echo 'export PYTHONPATH=$PYTHONPATH:$HOME/pox' >> ~/.profile
    ```

* Clone NetASM
    ``` bash 
    $ cd ~/
    $ git clone https://github.com/NetASM/NetASM-python.git netasm
    ```

* Add NetASM to PATH and PYTHONPATH environment variables
    ``` bash
    $ echo 'export PATH=$PATH:$HOME/netasm' >> ~/.profile
    $ echo 'export PYTHONPATH=$PYTHONPATH:$HOME/netasm' >> ~/.profile
    ```

* Create `sudopy` alias
    ``` bash
    $ echo 'alias sudopy="sudo PYTHONPATH=$PYTHONPATH"' >> ~/.profile
    ```