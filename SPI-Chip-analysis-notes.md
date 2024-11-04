Get the device connected to the pi

Web Shell: 10.0.0.2:444

Web GUI: 10.0.0.2:8080

MB to Byte conversion site: https://www.gbmb.org/mb-to-bytes

Commands on a chip:
 - There are a bunch of hex commands that tell the chip to do something, this is utilized in the SPI commands

## SPI Commands

Start logic capture first:
 - Open up tool for "logic" (looks like a rainbow microchip)

`spidetect` - Do this first to see how fast it is

`spiread -l [length in bytes] -o [name, default output.bin]`
 - Don't play with the speed, the default is fine

Run `strings` on the file to see if it has stuff

Use scp from the lab computer (not the pi) to pull the file

On WSL: `binwalk -eM [.bin file]`

## Debugging

Using a logic analyzer (wireshark but for voltage)

 - Chipselect (CS) should be brought low first
 - Clock - a way for the pi to know the right speed for pulling the data from the chip
   - Will always be up and down
   - Only interprets data while clock is high 
   - There are some cases while data should be interpreted while clock is low, this will be on the data sheet, search for CPOL to check for this

If you are having problems with the default settings, go to the data sheet and think about changing some stuff

### Logic

 - You can use this tool to reverse engineer the pinout
 - Default speed to 4 (for the crappy little ones)
 - If your doing a larger logic capture turn up the memory buffer size and timer