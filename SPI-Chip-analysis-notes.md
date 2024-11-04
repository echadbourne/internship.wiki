Get the device connected to the pi

Web Shell: 10.0.0.2:444

Web GUI: 10.0.0.2:8080

MB to Byte conversion site: https://www.gbmb.org/mb-to-bytes

Commands on a chip:
 - There are a bunch of hex commands that tell the chip to do something, this is utilized in the SPI commands

## SPI Commands

`spidetect` - Do this first to see how fast it is

`spiread -l [length in bytes] -o [name, default output.bin]`
 - Don't play with the speed, the default is fine