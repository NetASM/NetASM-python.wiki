## Understanding with HUB Example

Let’s take a look at the Hub example in detail.

The code below shows the program for the Hub example written in NetASM.

``` python
from netasm.netasm.core import *


def main():
    decls = Decls(TableDecls())

    PORT_COUNT_BITMAP = 0xFFFF  # mean [... bit(1): port_2, bit(0): port_1]

    code = I.Code(
        Fields(),
        I.Instructions(
            I.OP(
                O.Field(Field('outport_bitmap')),
                O.Field(Field('inport_bitmap')),
                Op.Xor,
                O.Value(Value(PORT_COUNT_BITMAP, Size(16))),
            ),
            I.HLT()
        )
    )

    return Policy(decls, code)
```

Almost every program in NetASM, starts by importing `netasm.netasm.core` module. It contains definitions of the syntax and semantics of the NetASM language.

The `code` shown in the latter half of the program above, is a tuple consisting of `Fields` (serving as code arguments) and `Instructions` (the actual assembly code). The `code` has two instructions: `OP` and `HLT`. The `OP` instruction performs an `Xor` operation on the `inport_bitmap` field with `PORT_COUNT_BITMAP` and stores its result in the `outport_bitmap` field of the header. The `Xor` operation sets all bits of the `outport_bitmap` field to 1s except the bit for the incoming port, effectively performing a flood operation. A brief description and usage of `OP` and `HLT` instructions are provided [here]().

> Note: both `inport_bitmap` and `outport_bitmap` are reserved fields.


## Understanding with Learning Switch Example







