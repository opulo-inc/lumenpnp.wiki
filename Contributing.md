If you would like to contribute to the project, awesome! Here's some general guidelines for how to participate in development:

# General
* PRs should be self-contained nuggets of improvement. Each commit to master should stand alone as a viable Index build.
* Please be as descriptive as possible about your PR and what it is you changed. If your PR represents an actual test you did on a build you're doing yourself, awesome! Please include any information about how the update performed on your build.
* Ensure that your PR is adhering to the general system architecture that has already been established. For example, don't submit a PR that switches communication to the feeders to SPI. If you'd like to make a large change to the machine's architecture, feel free to [pop into the Discord Server](https://discordapp.com/invite/TCwy6De) and drop it into #index-dev!
* The master branch contains the most reliable version of the design, not the most up to date. Features are developed in separate branches, then merged in once they're confirmed to be as good as or better than what's in master.

# Mechanical
* CAD is done in FreeCAD. All parts are modeled separately in their own FCDStd file, and then put into a final assembly file.
* Stick to Metric where possible
* Use M3 and M5 hardware whenever possible.
* Favor captive nuts as opposed to heat set inserts. They are easier to install, much cheaper, and much less likely to pull out.
* All custom parts should heavily consider printability in FDM. Try to allow parts to fit within a 150mm X 150mm X 150mm build volume. Design your parts around printing support-free.

# Electrical
* All PCB design is done in KiCAD
* 2-layer boards are standard. 4-layer boards are used if it truly is required for routing, power delivery, RF, or other specific reasons. Spending a bit more time to route a board is worth the saved cost for all the folks ordering them.
* All passives should be 0805, unless absolutely necessary. This is to aid in reliability of being picked and placed, but also so that folks can easily hand solder if they wish.
* For parts such as connectors, jacks, and other large parts, use a hybrid footprint. This means using a footprint that allows for both a THT and an SMD part to occupy the same space.
* While working on a new version of a PCB, immediately update the silkscreen to the next revision number, along with "-beta" appended. This signifies that any board ordered before the official release may have issues or differences with official documentation.

# Using Git
The Index Github repo operates under a feature-branch methodology. This means that work for an enhancement or bugfix happens in a separate branch made specifically for that change (or series of changes), then merged into master once it's complete. 

### Versioning
Any commit to master is a valid build (starting with version 2.0). Every valid build requires a new version number, using semantic versioning (for example, 2.14.9). Changes to the first digit are non-backwards compatible changes, changes to the second digit adds features, and changes to the third denotes bugfixes. All parts, PCBs, firmware builds, and config files within that commit are compatible. The build version number, along with all part numbers included in a build are listed in `version.json`. 

Because of this, versioning for the Index and all of its parts is important for tracking which part versions are included in which build. Every component in the Index has a unique **part number**. All part numbers refer to a single component in the machine. A list of every part number in the project is in `parts.csv` in the root directory of this repo. Refer to this before adding a part number to ensure there are no repeats. Product-specific parts should live within the product's dedicated folder. Parts that can be shared (like hardware, connectors, etc) are stored in the `lib` folder. The format for part numbers are as follows:

`PRT-0001-00`

where:
* `PRT` is a capital, three letter part type designator. This says what kind of part it is.
* `0001` is a part ID unique within the part type designator. For example, IJM-0001-00 and FDM-0001-00 are valid, unique part numbers.
* `00` is the revision. Any time there is a design change, no matter how small, the revision number needs to be incremented. This only counts for actual changes in the design. Assembly instructions or vendor changes should not cause an uprev.

Below is a list of valid part type designators:
* OTS - Off The Shelf. Can be purchased directly from a vendor.
* FDM - Fused Deposition Modeling. A part printed on an FDM machine.
* PCB - Printed Circuit Board. Just references the actual board itself, not the components that populate it (which are considered OTS).

### Issues and Tags
All feature requests, bugs, and planned enhancements are logged as Issues in Github. There are multiple different tags that we use to keep track of them. There are four types of tags:

**Product:**
These indicate which product the issue is relevant to. Either `index` or `feeder`

**Type:**
These indicate if it's fixing an active problem, or an improvement. Either `bug` or `enhancement`

**Discipline:**
These indicate what skillset is required to complete the task. All relevant from the following should be chosen: `cad`, `code`, `pcb`, or `documentation`

**Misc:**
These indicate an extra bit of info that can be helpful to filter by. `marlin` and `openpnp` are included because sorting by these tags can help bundle changes into the same PR for less interference with an existing project. `help wanted` and `good first issue` are helpful for folks looking to help contribute. `requires validation` indicates a bit of prototype and testing work needs to be done before work on the issue can begin. `wontfix` is for issues we've decided not to pursue.

# Things We've Tried
The following is a list of design decisions we've chosen not to make. Please do not suggest we implement these as they've already been considered and deemed not worth doing (unless of course you have reasoning that makes our reasoning irrelevant!).
## Feeders
* Communication over I2C - I2C is not meant for communicating over long stretches in noisy environments. It also inherently requires an address which limits our ability to be flexible with communication. RS-485 is much better suited for communication in electrically noisy environments, does not require an address (but we can implement one in software), and uses the same number of wires.
* Using a stepper motor for tape movement - we looked at sourcing for stepper motors that are small and thin enough to fit within the feeder's maximum allowable dimensions, and they were quite difficult to source reliably, aside from the infamous 28BYJ-48 stepper motor. We tested this motor's strength and it does not have nearly the power required to reliably move tape. The TT DC motor we chose is plenty strong, does not require any external gearing as it has its own gearbox, and is simple to drive.
* Passively peeling the tape film - while other feeder designs have successfully implemented a passive peel mechanism, either in the style of a "[https://feederfinger.com/](feeder finger)," or some type of gearing mechanism, we favored adding a second motor for the reliability, and to prevent the hassle of printing a gearing solution to handle it.
* Using DIP switches for setting the feeder ID - The main reason the DIP switch is out is because it would have to be placed on the feeder itself, instead of the feeder floor. The reason for this is that there aren't enough data lines with either an RJ-45 or with the spring fingers to transfer the 5 bits of data necessary from the floor to the feeder. If we put them on the feeder, we're adding the extra step of reconfiguring the switches in the process of swapping out feeders, plus introduce an extra opportunity for operator error in case someone forgets to switch them. Ultimately, the one resistor on the feeder floor that does the identification costs less than the DIP switch we'd need (especially because it would have to be SMD, right angle, and ideally with piano switches to make it easier to change).
## Frame
* Why not use ODrives? - cost, mainly. This machine's main goal is to place parts, and be accessible. This means using commonly available and inexpensive hardware. Standard NEMA stepper motors are very inexpensive, along with the cost of the drivers. If folks require the speed that an ODrive gantry system would provide, it's likely they'd be looking at an off-the-shelf solution like a Neoden as opposed to building an Index.
