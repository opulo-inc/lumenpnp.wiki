As we're bringing up the Mobo Rev03 motherboard, let's keep track of issues we know about. Some of these may not be issues but may be suggestions based on the board design. ie, not all of these may end up confirmed and fixed.

# Issues
## Caps for main chip crystal should be 10 pF (@daveismith/@sphawes)
Note: The values on the BOM are 22pF and do not work. This appears to only affect the ability to use the DFU bootloader over USB. Current calculations indicate the value should probably be about 18pF but experimentation has shown that 16pF doesn't work, but 10pF does. It's been confirmed by both @daveismith & @sphawes that replacing C2 & C4 with 10pF caps enables the DFU bootloader.
Note (EdHayes3): Many Crystals have built in capacitance. Check datasheet. May not need external capacitors. Selected one looks to have the capacitance included.

- [x] Confirmed? (@daveismith/@sphawes)
- [ ] Fixed in next revision?

## Silkscreen +/- for main power is backwards (Triton)
- [x] Confirmed? (@G-Pereira)
- [ ] Fixed in next revision?

## The RS485 chip may not like being on a software serial port (Justin Nesselrotte)
- [ ] Confirmed? (who confirmed it?)
  - seems to be fixed with some code changes which were introduced in https://github.com/index-machines/Marlin/pull/3
- [ ] Fixed in next revision?

## Labels for the Host USB data lines are flipped (Arturo182)
- [ ] Confirmed? (who confirmed it?)
- [ ] Fixed in next revision?

## Endstop connectors have the supply pins swapped (G-Pereira)
- [ ] Confirmed? (who confirmed it?)
- [ ] Fixed in next revision?