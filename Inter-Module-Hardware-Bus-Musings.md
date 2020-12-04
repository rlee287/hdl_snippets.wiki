Ideas for a bus standard somewhere in between Wishbone and AXI-Lite. (At some future point this should be copied into another repo and given a proper specification document.)

Two channels: a read channel and a write channel.

Goals (immutable):
* Simultaneous reads and writes without too much extra complexity
* Push as much implementation complexity as possible onto controllers and away from peripherals
* Well-defined semantics for which happens if both read and writes are attempted simultaneously to the same address
* Return all results at the same time as when they are ready (i.e. no separate W and B channels as AXI does it)
* Allow for very simple implementations while also scaling robustly to very complex designs when more performance is required
  * 100% throughput support, while provide signalling semantics that support <100% throughput
  * If there ends up being a base version and extended version, a base to extended converter should be able to pass through core signals and tie new ones to constants

Other goals (mutable):
* Consequences of "Push as much implementation complexity as possible onto controllers and away from peripherals"
  * Skid buffers, if required, should go on controlling interfaces (this would be an immutable goal but I'm beginning to doubt if this is actually possible with registered signals)
  * The simplest peripheral should be able to achieve 100% throughput without requiring a FIFO-type structure
* Result of reading and writing to same address: both are rejected with an error
* There is no backpressure when results are sent from a peripheral to a controller: the controller should only have as many outstanding transactions as it is prepared to handle responses for

Bus definition will include a ready-made set of formal properties (and ideally bus standard converters).

Signal set (basic):

 * Handshakes: `*REQ`, `*ACK`, `*DONE`
 * Data: `*ADDR`, `*DATA`, `*STATUS`, `*STRB`

Wavedrom brainstorming:

```
{signal: [
  {name: "clk",    wave: "p......|......."},
  ["write",
  {name: "waddr",  wave: "x3x4.x.|x5678x."},
  {name: "wstrb",  wave: "x3x4.x.|x5678x."},
  {name: "wdata",  wave: "x3x4.x.|x5678x."},
  {name: "wreq", wave: "0101.0.|.11110."},
  {name: "wack",  wave: "1.0.10.|1.11111"},
  {name: "wdone",  wave: "0..1010|..11110"},
  {name: "wstatus",wave: "0..3040|..56780"}
  ],
  ["read",
  {name: "raddr",  wave: "x3x4.x.|x5678x."},
  {name: "rstrb",  wave: "x3x4.x.|x5678x."},
  {name: "rreq", wave: "0101.0.|.11110."},
  {name: "rack",  wave: "1.0.10.|1.11111"},
  {name: "rdone",  wave: "0..1010|..11110"},
  {name: "rdata",  wave: "0..3040|..56780"},
  {name: "rstatus",wave: "0..3040|..56780"}
  ]
]}
```

Definitions of core types:

 * **Controller cores** include CPUs and other drivers that issue transactions to other cores. These cores only have a controlling interface.
 * **Peripheral cores** include peripherals that receive transactions and act on them. These cores only have a peripheral interface.
 * **Infrastructure cores** include interconnects, FIFOs, and other cores that map transactions received from a peripheral interface to transactions issued through a controlling interface. Infrastructures do not perform nontrivial conversions, e.g. a MM2MM DMA core that has a peripheral interface for control/status and 2 memory-mapped controller interfaces should be considered a peripheral and two controllers that internally interact with each other. (This may need to be defined more clearly.)

Signal semantics:

`*REQ` signals from a controller to a peripheral signal when the data being transmitted is valid. `*ACK` signals from a peripheral to a controller signal an acknowledgement of the request. Data must be held constant while `*REQ` until `*REQ` and `*ACK` simultaneously for a clock cycle. `*DONE` is pulsed for a single clock cycle to signal a response from a peripheral to a controller to send a response. Data signals (e.g. `RDATA`) must be sent on the same clock cycle. Responses must be sent in order.

A peripheral interface may tie together `*ACK` and `*DONE`, in which case the handshaking may reduce to the `*VALID` and `*READY` handshaking of the AXI protocol. A peripheral interface may also tie `*ACK` high if it never needs to provide backpressure.

`*DATA` and `*STRB` have the same meaning as in the AXI protocol. This specification also allows for an `RSTRB` to avoid attempted reads from write-only bytes.

Unsure points:

* Allow or block combinational paths between inputs and outputs? (Initial thought is allow for peripherals and disallow for infrastructures, but would this cause problems down the line? Would this be compatible with the goal of avoiding skid buffers on peripherals?)
* Allow or forbid bus aborts? Thinking not having bus aborts to push the complexity of aborting/finishing out transactions onto controllers and infrastructures?
* Burst support? This shouldn't be necessary if 100% throughput is possible without bursts, but may still be useful for cores like a caching intermediary or for DDR RAM interfaces. If bursts, then burst limit length?
* ID signal for reordering? Add requirement that peripherals will only see a single ID value-would this solve the complexity issues that come with the `ID` signal in AXI? (This could alternately be solved by shrinking the number of possible ID values significantly)
* `*CACHE` signal to determine cachability (but then what about cache coherence? Adopt a snoopy cache?)

Concerns:
* An insufficiently deep FIFO on the controller side (for peripheral latency) could drastically drop throughput to 50% because of a send-wait-catchup cycle
* Add some way to lock the bus and perform a set of atomic operations

Cores to provide (some of these may be useful for other buses as well):
* Infrastructures
  * Interconnects
  * Size converters
  * Conversion to/from AXI-Lite
    * Do not know enough about Wishbone to attempt writing bus protocol converters for it
    * Currently lack the expertise required to attempt tackling full AXI
  * Endian-ness converters (May synthesize to wires but also potentially complicated by unaligned accesses)
* Example controllers and peripherals