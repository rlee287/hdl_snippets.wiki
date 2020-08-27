Ideas for a bus standard somewhere in between Wishbone and AXI-Lite.

Two channels: a read channel and a write channel.

Goals:
* Simultaneous reads and writes without too much extra complexity
* Well-defined semantics for which happens if both read and writes are attempted simultaneously to the same address: both are rejected with an error
* Skid buffers, if required, should go on controlling interfaces (people will be developing peripherals much more often than controllers and infrastructures)
* Return all results at the same time as when they are ready (i.e. no separate W and B channels)
* At most one outstanding transaction on each channel at a time
* No separate burst support (this shouldn't be necessary if 100% throughput is possible without bursts).

Bus definition will include a ready-made set of formal properties (and ideally bus standard converters).

Possible signal set:

 * Handshakes: `*VALID`, `*ACK`, `*DONE`
 * Data: `*ADDR`, `*DATA`, `*STATUS`, `*STRB`

Wavedrom brainstorming:

```
{signal: [
  {name: "clk",    wave: "p......|......."},
  ["write",
  {name: "waddr",  wave: "x3x4.x.|x5678x."},
  {name: "wstrb",  wave: "x3x4.x.|x5678x."},
  {name: "wdata",  wave: "x3x4.x.|x5678x."},
  {name: "wvalid", wave: "0101.0.|.11110."},
  {name: "wrecv",  wave: "1.0.10.|1.11111"},
  {name: "wdone",  wave: "0..1010|..11110"},
  {name: "wstatus",wave: "0..3040|..56780"}
  ],
  ["read",
  {name: "raddr",  wave: "x3x4.x.|x5678x."},
  {name: "rstrb",  wave: "x3x4.x.|x5678x."},
  {name: "rvalid", wave: "0101.0.|.11110."},
  {name: "rrecv",  wave: "1.0.10.|1.11111"},
  {name: "rdone",  wave: "0..1010|..11110"},
  {name: "rdata",  wave: "0..3040|..56780"},
  {name: "rstatus",wave: "0..3040|..56780"}
  ]
]}
```

Definitions of core types:

 * **Controller cores** include CPUs and other drivers that issue transactions to other cores. These cores only have a controlling interface.
 * **Peripheral cores** include peripherals that receive transactions and act on them. These cores only have a peripheral interface.
 * **Infrastructure cores** include interconnects, FIFOs, and other cores that map transactions received from a peripheral interface to transactions issued through a controlling interface. Infrastructures do not perform nontrivial conversions, e.g. a MM2MM DMA core that has a peripheral interface for control/status and 2 memory-mapped controller interfaces should be considered a peripheral and two controllers that internally interact with each other.

Signal semantics:

`*VALID` signals from a controller to a peripheral signal when the data being transmitted is valid. `*RECV` signals from a peripheral to a controller signal an acknowledgement of the request. Data must be held constant while `*VALID` until `*VALID` and `*RECV` simultaneously for a clock cycle. `*DONE` signals a response from a peripheral to a controller. Data that is sent in this direction (e.g. `RDATA`) must be sent on the same clock cycle. A peripheral interface may tie together `*RECV` and `*DONE`, in which case the handshaking may reduce to the `*VALID` and `*READY` handshaking of the AXI protocol.

`*DATA` and `*STRB` have the same meaning as in the AXI protocol.

Unsure points:

Would `*STALL` be a better name than `*RECV`, with the signal inverted from its current meaning?

Allow or block combinational paths between inputs and outputs? (Initial thought is allow for peripherals and disallow for infrastructures, but would this cause problems down the line? Would this be compatible with the goal of avoiding skid buffers on peripherals?)

Allow or forbid bus aborts? Thinking not having bus aborts to push the complexity of aborting/finishing out transactions onto controllers and infrastructures?