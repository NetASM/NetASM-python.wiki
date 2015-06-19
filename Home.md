## NetASM Homepage
[www.netasm.org](http://www.netasm.org)

---

## NetASM-python

### Overview

NetASM is a network assembler that takes high-level SDN languages (NetKAT, P4, etc.) and maps the primitives to device-specific directives in FPGAs and various chipsets. It's a nascent work on building a network assembly language for programmable network devices (e.g., FPGAs, RMT, Intel’s FlexPipe, NPUs). NetASM provides assembly instructions that directly reflect the capabilities of the underlying device, thus providing either a human programmer or compiler precise, fine-grained control over the device’s resources. It exposes the details in the language such as creating tables and defining layouts of the processing pipeline. 

NetASM is analogous to an x86 or MIPS-like instructions set.  However, unlike updating main memory and registers, it defines the layout (i.e., topology and states) of the data plane. Topology defines how the packet is traversed through the data plane, and state refers to the type of memory element (i.e., register or table). These state elements have a well-defined data structure and type declaration in NetASM, which makes it easy to identify bugs early in the compilation process.

### Tutorial

* [Running NetASM](Running-NetASM) `start here`
* [Configuring NetASM Switch from Command Line](Configuring-NetASM-Switch-from-Command-Line)
* [Using NetASM Switch with Mininet Python API](Using-NetASM-Switch-with-Mininet-Python-API)
* [Controlling NetASM Switch using POX](Controlling-NetASM-Switch-using-POX)
* [Understanding NetASM with the HUB Example]()
* [Understanding NetASM with the Learning Switch Example]()
* [NetASM Instruction Set]()

### Additional Documentation

* [Building the NetASM VM](Building-the-NetASM-VM)
* [Command Line Utility (CTL)](Command-Line-Utility-(CTL))

## Contact Information

Visit [here](Contact-Information).