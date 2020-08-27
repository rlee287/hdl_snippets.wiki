Ideas for a bus standard somewhere in between Wishbone and AXI-Lite.

Two channels: a read channel and a write channel.

Goals:
* Simultaneous reads and writes without too much extra complexity
* Well-defined semantics for which happens if both read and writes are attempted simultaneously to the same address: both are rejected with an error
* Skid buffers, if required, should go on controlling interfaces (people will be developing peripherals much more often than controllers and infrastructures)
* Return all results at the same time as when they are ready (i.e. no separate W and B channels)
* At most one outstanding transaction on each channel at a time
* No separate burst support (this shouldn't be necessary if 100% throughput is possible without bursts).

Bus definition will include a ready-made set of formal properties (and ideally bus standard converters)

Possible signal set:

 * Handshakes: `*VALID`, `*ACK`, `*DONE`
 * Data: `*ADDR`, `*DATA`, `*STATUS`, `*STRB`

```
{signal: [
  {name: "clk",    wave: "p......|......."},
  ["write",
  {name: "waddr",  wave: "x3x4.x.|x5678x."},
  {name: "wstrb",  wave: "x3x4.x.|x5678x."},
  {name: "wdata",  wave: "x3x4.x.|x5678x."},
  {name: "wvalid", wave: "0101.0.|.11110."},
  {name: "wrecv",  wave: "1.0.10.|1.1111."},
  {name: "wdone",  wave: "0..1010|..11110"},
  {name: "wstatus",wave: "0..3040|..56780"}
  ],
  ["read",
  {name: "raddr",  wave: "x3x4.x.|x5678x."},
  {name: "rstrb",  wave: "x3x4.x.|x5678x."},
  {name: "rvalid", wave: "0101.0.|.11110."},
  {name: "rrecv",  wave: "1.0.10.|1.1111."},
  {name: "rdone",  wave: "0..1010|..11110"},
  {name: "rdata",  wave: "0..3040|..56780"},
  {name: "rstatus",wave: "0..3040|..56780"}
  ]
]}
```

Definitions of core types:

 * **Controller cores** include CPUs and other drivers that issue transactions to other cores. These cores only have a controlling interface.
 * **Peripheral cores** include peripherals that receive transactions and act on them. These cores only have a peripheral interface.
 * **Infrastructure cores** include interconnects, FIFOs, and other cores that map between input requests and output requests. Infrastructures do not perform nontrivial conversions, e.g. a MM2MM DMA core that has a control interface and 2 memory-mapped interfaces should be considered a peripheral and two controllers that internally interact with each other.