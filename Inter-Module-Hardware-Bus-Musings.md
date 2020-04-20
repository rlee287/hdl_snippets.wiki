Ideas for a bus standard somewhere in between Wishbone and AXI-Lite.

Two channels: a read channel and a write channel

Goals:
* Simultaneous reads and writes without too much extra complexity
* Well-defined semantics for which happens if both read and writes are attempted simultaneously to the same address
* Skid buffers, if required, go on master interfaces (people will be developing peripherals/slaves much more often than masters)
* Return all results at the same time as when they are ready (i.e. no separate W and B channels)
* At most one outstanding transaction on each channel at a time
* No separate burst support (this shouldn't be necesssary if 100% throughput is possible without bursts)

Bus definition will include a ready-made set of formal properties (and ideally bus standard converters)

Possible signal set:

Handshakes: *VALID, *PROCESSING(?), *READY
Data: *ADDR, *DATA, *STATUS, *STRB