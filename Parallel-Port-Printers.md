### [HP Deskjet 1220C](http://www.farnell.com/datasheets/17727.pdf)

Status: **tentatively working**

Hardware used: v1 milled prototype
Date: 6 Aug 2017

A quick test sort of worked, possibly with some small amount of data loss.
Only one page was printed - a PDF of the v1 board layout on ledger paper.

It was later discovered that the lack of line termination on v1 was a real problem and a DB25 to Centronics adapter cable several feet long was used here.

This should be retested with v2 or v3 hardware.

See also https://github.com/worlickwerx/pi-parport/issues/6

### EPSON Stylus Color 640 Inkjet Printer

Status: **working**

Hardware usd: v4
Date: Oct 21 2020

A quick test of printing an image worked very well.  However, when doing the test there were ink problems.  Note that this printer's inkjet cartridge is discontinued by the manufacturer, and the Ghostscript printer drivers are listed as deprecated.  Save the cartridges, use those inkjet refill and cleaning kits, and be ready to compile an old version of Ghostscript if needed in the future!