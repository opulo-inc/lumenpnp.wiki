As we're bringing up the Mobo Rev03 motherboard, let's keep track of issues we know about. Some of these may not be issues but may be suggestions based on the board design. ie, not all of these may end up confirmed and fixed.

# Issues
## Caps for main chip crystal should be 10 pF (@daveismith/@sphawes)
Note: The values on the BOM are 22pF and do not work. This appears to only affect the ability to use the DFU bootloader over USB. Current calculations indicate the value should probably be about 18pF but experimentation has shown that 16pF doesn't work, but 10pF does. It's been confirmed by both @daveismith & @sphawes that replacing C2 & C4 with 10pF caps enables the DFU bootloader.
Note (EdHayes3): Many Crystals have built in capacitance. Check datasheet. May not need external capacitors. Selected one looks to have the capacitance included.

- [x] Confirmed? (@daveismith/@sphawes/@G-Pereira)
- [ ] Fixed in next revision?

## Silkscreen +/- for main power is backwards (Triton)
- [x] Confirmed? (@G-Pereira)
- [ ] Fixed in next revision?

## The RS485 chip may not like being on a software serial port (Justin Nesselrotte)
- [x] Confirmed? (Justin Nesselrotte on video call with other devs)
  - seems to be fixed with some code changes which were introduced in https://github.com/index-machines/Marlin/pull/3
  - Nope, not fixed, you can't run multiple software serial devices and have multiple listen.
- [ ] Fixed in next revision?

## Labels for the Host USB data lines are flipped (Arturo182)
- [x] Confirmed? (@G-Pereira)
- [ ] Fixed in next revision?

## Endstop connectors have the supply pins swapped (@G-Pereira)
- [x] Confirmed? (Justin Nesselrotte)
- [ ] Fixed in next revision?

## Motor driver circuits have a 10k resistor instead of a 1k resistor for cs/uart configuration (@G-Pereira)
- [x] Confirmed? (Justin Nesselrotte)
- [ ] Fixed in next revision?

## Motor driver circuits have MS2_CS_UART configuration selector connected to 3.3V instead of CS_UART (@G-Pereira)
- [x] Confirmed? (Justin Nesselrotte)
- [ ] Fixed in next revision?

## Y + A Motor driver circuits have both coils swapped so one motor is not the reverse of the other (@G-Pereira)
- [x] Confirmed? (Justin Nesselrotte)
- [ ] Fixed in next revision?