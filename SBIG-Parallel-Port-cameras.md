Status: **working** with modified sbig-parport device driver

The motivation for this project was to support SBIG parallel port astronomy
cameras.  SBIG provided a Linux device driver that basically bit-bangs their
protocol on the 8 data out and 5 status in lines.  I updated it and changed
it to use the parport stack so it didn't need to hardwire the legacy PC port
addresses.  That made it possible to use on non-PC hardware, provided there
was a parport driver available.

To use, clone the [sbig-parport](https://github.com/garlick/sbig-parport) repo.
Follow instructions for installing the udev rules, then after loading the `parport`
and `parport-gpio` modules,
```
$ sudo insmod sbiglpt.ko
```
You'll see sbiglpt acquire the parallel port on the console:
```
sbiglpt0: using parport0
```
after which SBIG-enabled applications based on their SDK will find the LPT1
camera.

#### Conflict with other modules

Ensure that the `lp` and `ppdev` drivers are not loaded at the same time as `sbiglpt`.

You may wish to add them to the module blacklist.