Status: **untested**, definitely won't work without _some_ kernel hacking

The parallel port version's kernel module calls `inb()` and `outb()` (via various `r_` and `w_` cpp macros) directly on the legacy port addresses, so at minimum those would need to be changed to use the equivalent parport operations.

See:

https://github.com/torvalds/linux/blob/master/drivers/scsi/ppa.c

https://github.com/torvalds/linux/blob/master/drivers/scsi/ppa.h