Here's a number of notable historic hacks or rare uses parallel ports were involved in, not all of them may be viable or tested with `pi-parport`.

* Parallel port printer emulation: The SN74LVC161284 chip is actually designed for device-side use rather than host-side use, with an additional control signal, the `pi-parport` board could be used with parallel port printer emulator software.  Actually, it probably makes sense to wire the cable without the paper error signal since a virtual printer "never" runs out of paper.

* IEEE 1284 Level II cables, signaling, and daisy chaining: Although the SN74LVC161284 chip is built to support this, virtually no one ever used this since PC parallel ports just used standard DB25 connectors, not Mini-Centronics.  Nevertheless, with circuit board modifications to expose the additional signal pins, these connectors can be used with a proper adapter.

* LED control, tactile switches, simple external peripherals: Now only for nostalgia, you can do the same with Raspberry Pi's GPIO pins directly.

* "Poor man's JTAG" or "Xilinx cable": <http://ciclamab.altervista.org/hard_corpo_jtag.htm>.  Except for nostalgia purposes, nowadays this is no longer as relevant since you can just wire directly to the Raspberry Pi's GPIO pins instead.

* "Poor man's parallel SCSI": Some obscure folks may have created a poor man's SCSI adapter back in the day that just built combinatorial logic and resistors in front of a PC parallel port to connect to SCSI devices, but it's even simpler with the `pi-parport` board due to the SN74LVC161284 chip's support for IEEE 1284 Level II.  Some notable peripherals were designed to be able to attach via either SCSI or parallel port.  You could even argue that IEEE 1284 Level II is really just a "SCSI wannabe" that failed in the marketplace.

  Nevertheless, the RaSCSI board provides for a better Raspberry Pi SCSI interface.

* `pi-parport` running on RaSCSI hardware: The RaSCSI board is sufficiently versatile that it could also function as a `pi-parport` device.  This has not been tested yet, but all that would be needed is some pinout rewiring, resistors, and an updated device tree overlay.