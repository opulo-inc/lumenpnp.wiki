### Should I build an Index?
It depends! If you are looking for a functional PnP that you can use for assembling your PCBAs, then probably not. If you're looking to help find bugs and be part of the development process, then heck yeah! There is still a lot of work to do to get designs optimal, information organized, and limitations determined. 

### Ok, I'll only build parts that are finished. What part is most complete?
All parts are likely to change. It's likely that any PCB you order or part you print will be out of date in a few months. It's also not guaranteed that any part of the project is completely functional. 

### So, when is it "done"?
If "done" means "no new updates," then hopefully never! Adding features and improving metrics can always be worked on. If "done" means "building this results in a working machine," then you should keep your eyes peeled for a 2.0 release. The 1.0 was to put everything online and have folks help out with the development process, but 2.0 will be a state where you could build it yourself and use it to make boards at home. If you're looking for a tool and not a project, I'd hang tight until that glorious 2.0 shines forth. For more information on completion, check out the project's [milestones](https://github.com/index-machines/index/wiki#milestones).

### Can you update the repo?
This repository is updated continuously. All work is pushed on a daily basis to the relevant feature branch. If you don't see updates in the repo, it's likely you're looking in master and the changes are in another branch.

### Where can I buy the parts to build one?
Every time we make an update to the mechanical CAD, we reexport a new BOM (Bill of Materials). This lives in the repo, found [here](https://github.com/index-machines/index/blob/master/pnp/INDEX%20BOM%20-%20MECH.csv). If you want the BOM from a different branch, just select a different branch and look for the same file.
For circuit boards, we're currently tracking components in the KiCad file itself, and upon every push to GitHub we have a CI that creates an `export` folder with a ton of useful files, like a CSV BOM, BOMs meant for certain board houses, gerber files, and an IBOM population guide HTML page. This folder can be found in the directory with the PCBs design files.

### Why are you using Marlin? Isn't Smoothieware the official firmware supported by OpenPnP?
Yes, Smoothieware is the officially supported firmware by OpenPnP, but 1) that comment was written ages ago, much earlier in Marlin's development, and 2) getting it to talk to Marlin isn't very difficult. Marlin is also designed to be super flexible across multiple different hardware platforms, making it a great choice for people that want to design their own board, or modify the Index motherboard in some way.

### Why don't you identify feeder position by...?
We had a lot of back and forth about how to tell the feeder what slot it's in. Voltage dividers, EEPROMs, custom single-wire protocols, adding a microcontroller to the slot, etc. This was easily the most discussed part of the project. After a lot of deliberation, we settled on using a 1Wire EEPROM. Here is the reasoning:

Pros:
* It's pretty cheap per part. Not as cheap as using resistors for a voltage divider, but manageable.
* Only one pin is required on the spring finger connector.
* It's expandable, so we can easily support more feeders on the same RS-485 bus, or even store other data in them if we want to.
* All feeder floor boards have the same BOM, which greatly simplifies production.
* It's reliable. Resistor voltage dividers would likely work well with the sufficiently precise resistors, but digital data storage is definitely preferable to analog.

Cons:
* The ID isn't visible inherently by observing the components. This can be mitigated by adding some silkscreen area on the board to write it!
* This method requires programming. This is acceptable only because 1) it's a one time process that only needs to happen at setup, and 2) it can be done by the feeder, so anyone can do the programming pretty easily.

### Why aren't you using that microcontroller for the feeder/mobo? It's sold out!
Building a board at all during a global silicon shortage is tough work! Designing a PnP that others will build has additional challenges as well. We chose two very popular chips, the STM32F407VET6 and the STM32F103C8T6 to be the main processor for the motherboard and feeders, respectively. As chips start to come back in stock, we suspect those chips will be available faster than other chips.

We probably could also run on other chips (like attiny's) for things like the feeder, but we want to validate the full functionality of it all before designing many different variants and writing firmware to handle each of those variants. The reality is, those chips may also become scarce making a lot of our work be in vain.

The project has secured a number of chips for the main motherboard and the project can be used without index feeders, as those chips are the ones we're most worried about. Time will tell what the best options for everything will be, and none of us can predict the future. We're just as frustrated by the shortage as you are. :)

# Things We've Tried
The following is a list of design decisions we've chosen not to make. Please do not suggest we implement these as they've already been considered and deemed not worth doing (unless of course you have reasoning that makes our reasoning irrelevant!).
## Feeders
* Communication over I2C - I2C is not meant for communicating over long stretches in noisy environments. It also inherently requires an address which limits our ability to be flexible with communication. RS-485 is much better suited for communication in electrically noisy environments, does not require an address (but we can implement one in software), and uses the same number of wires.
* Using Modbus - We considered using Modbus for communicating with the feeders, but if we were to implement it, it would be rolled into mainline Marlin, which is quite an ask and a significant amount to add to the codebase. Instead, the protocol we settled on is heavily inspired by Modbus, but we made changes that better fit our use case (and also lets us send arbitrary data through Marlin instead of being tied to a protocol).
* Using a stepper motor for tape movement - we looked at sourcing for stepper motors that are small and thin enough to fit within the feeder's maximum allowable dimensions, and they were quite difficult to source reliably, aside from the infamous 28BYJ-48 stepper motor. We tested this motor's strength and it does not have nearly the power required to reliably move tape. The TT DC motor we chose is plenty strong, does not require any external gearing as it has its own gearbox, and is simple to drive.
* Passively peeling the tape film - while other feeder designs have successfully implemented a passive peel mechanism, either in the style of a "[feeder finger](https://feederfinger.com/)," or some type of gearing mechanism, we favored adding a second motor for the reliability, and to prevent the hassle of printing a gearing solution to handle it.
* Using DIP switches for setting the feeder ID - The main reason the DIP switch is out is because it would have to be placed on the feeder itself, instead of the feeder floor. The reason for this is that there aren't enough data lines with a spring finger connector to transfer the 5 bits of data necessary from the floor to the feeder. If we put them on the feeder, we're adding the extra step of reconfiguring the switches in the process of swapping out feeders, plus introduce an extra opportunity for operator error in case someone forgets to switch them. 

## Frame
* Why not use ODrives? - cost, mainly. This machine's main goal is to place parts, and be accessible. This means using commonly available and inexpensive hardware. Standard NEMA stepper motors are very inexpensive, along with the cost of the drivers. If folks require the speed that an ODrive gantry system would provide, it's likely they'd be looking at an off-the-shelf solution like a Neoden as opposed to building an Index.
* Why not use linear rails? - initially the reason to not go with linear rails is cost, but there do exist some less expensive rail options that would likely work alright. We have not yet found a reason to not use v-slot rollers, and they're less expensive than rails, so we're using them unless something proves they are necessary.

## Motherboard
* Why the STM32F407VGT6? - A combination of things led us to the STM32F407 as the processor. 
    * It's a powerful processor that will have no trouble running Marlin
    * It has enough peripherals onboard to control everything we want to
    * Built-in USB with DFU mode means we don't need a USB<->UART converter onboard, and firmware can easily be uploaded over USB.
    * More horsepower per dollar than other chip families
    * Already has Marlin/PlatformIO support
    * Same chip family as the feeder microcontroller, making development easier to manage
* Why that Aux pin configuration? - We wanted to break out as much as possible for folks to be able to add in modules and peripherals of their own design. After struggling to find a good standard of Aux port pinout, we decided to add plenty of IO, some with ADC and PWM support, along with SPI and I2C. We also supplied the VIN rail for powering motors and such, along with a 3V3 rail for easily powering a microcontroller without needing to add a voltage regulator to your module.
* Why Marlin? - Marlin is a mature, fully-featured, and highly configurable software package that fulfills almost all of the requirements we have for controller firmware. Especially with recent multi-axis support, Marlin can easily control all of the stepper motors the Index requires. It also has support for controlling WS2812B individually addressable LEDs, so driving ring lights works out of the box. Marlin also has support for many boards, meaning most configuration changes we make so that Marlin works for pick and place machines in general should carry over regardless of your hardware. Marlin is also known to work nicely with OpenPnP.
