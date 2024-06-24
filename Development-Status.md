This page is a regularly updated account of the current tasks being worked on in the LumenPnP project.

If you'd like to contribute, please check out our [Contributing](https://github.com/opulo-inc/lumenpnp/wiki/Contributing) page, outstanding [Github Issues](https://github.com/opulo-inc/lumenpnp/issues), and hop into the community [Discord Server](https://discordapp.com/invite/TCwy6De).

## LumenPnP

Lots of development is happening for the next major release of the LumenPnP (likely a v4.0.0 release). The main priority for this version is Design for Manufacturability (DFM) and EMI/EMC. 

All development for this next version is happening in the `rev05-mobo` branch.

### Motherboard

The LumenPnP motherboard is getting an update. REV05 of the board is in progress, and we're currently spinning up the second beta of the design, getting Marlin compiled, and starting to tweak settings for the myriad of changes this new version introduces (XY limit switches, dual Y motors, integrated stepper drivers). As of 240522, Marlin has been successfully compiled for the machine and is in a pretty stable state.

We've gotten cables into the Opulo office, and have fully tested the motherboard and movement using the REV05 mobo, with really good results! However, certification testing is gated behind getting cables with the proper sheathing and some tuned lengths in the door.

These cables have arrived, and it's clear that silicone cables are the optimal approach for both flexibility and ease of routing. 

### Frame

The frame is getting a couple new features:

- electronics and pneumatics in a separate control box, mounted to the left side of the machine
- separate X and Y drag chains
- better cable management at the head
- almost completely empty underside of the staging plate

These features are in the `rev05-mobo` branch.

Currently, the main source of development is the X cable chain support, which is made of a very large PCB. This board has been designed and ordered, and upon receipt we'll test its effectiveness. 

## Feeders

### Motherboard

We're starting to look into a new version of the feeder motherboard with a focus on efficiency and EMI/EMC. Still very early in the process, just beginning to think about what a new version would look like. @G-Pereira is looking into fixing a whine with the buck converter, general ESD protection, and EMC/EMI considerations.

### Frame

A new version of the spool arm is in development that more securely holds the spools in place. There are also a handful of tweaks to the main `frame` print that are in progress, reducing friction in the tape path and helping with printability.

@sphawes is also testing a new version of the worm gear in the feeder that greatly reduces the likelihood of the film being caught in the peel gear frame.

### Firmware

A patch to the packetization method for Photon is being tested. This patch, once merged, will vastly reduce the likelihood of a feeder dropping connection. This patch has just been successfully compiled for Marlin and Photon, and after being rolled out on the Opulo production line and significant testing, is a robust improvement. @sphawes and @jnesselr actively working on merging this into Marlin.

There is also a bit of work going into improving feeds for very thick tape, as sometimes the new control methodology introduced in v1.0.3 of Photon causes a timeout for these tapes. This new method adjusts the starting power for a feed operation based on the number of attempts.