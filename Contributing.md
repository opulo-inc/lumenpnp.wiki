If you would like to contribute to the project, awesome! Here's how to get started:

# Getting Set Up
Aside from cloning the repository, there's a few things to install. We've chosen software that works totally cross-platform, so you should be able to contribute regardless of your OS:
* [KiCAD](https://kicad.org/download/)
    * We use KiCAD for all of our PCB designs. Install the latest stable release, not the nightly build.
* [FreeCAD](https://freecadweb.org/downloads.php)
    * FreeCAD is our mechanical CAD package. It's scriptability and offline support make it ideal for managing with git and automating tasks. Make sure to install the latest stable release.
* [Visual Studio Code](https://code.visualstudio.com/#alt-downloads)
    * VS Code is an excellent IDE that we use for firmware development. Make sure to install the latest stable release.
* [PlatformIO VS Code Plugin](https://platformio.org/install/ide?install=vscode)
    * PlatformIO is a build system and debugger that installs on top of VS Code. This is what we use for compiling, debugging, and uploading firmware to the feeders and the motherboard.
* [Discord](https://discord.com/)
    * We use Discord to discuss changes and coordinate work. You can join the server using [this link](https://discordapp.com/invite/TCwy6De).

Once you have the relevant software installed, make a fork of the main Index repo. Then, clone the fork to your computer.

```git clone git@github.com:YOUR_USERNAME/index.git```

# Making a Contribution
The Index Github repo operates under a feature-branch methodology. This means that work for an enhancement or bug fix happens in a separate branch made specifically for that change (or series of changes). Individual contributors make changes in their forks, and merge them into the main repo's feature branch. Once the feature branch is done, it's then merged into master once it's complete. After the merge, the resultant commit is tagged with a new release number.

## Locking
When working with text, git does an excellent job handling merging two separate versions of a file. However, we are using git to track CAD files where a merge process is much less simple. To solve this issue, we use Git LFS (Large File Storage).

Git LFS is a tool for tracking and managing large binary files using git. We use it mainly for the `lock` feature it provides. Merging KiCAD and FreeCAD files is technically possible given that they're stored in plaintext, but completely infeasible. To prevent the need to merge them, we instead have one person lock the source file before starting editing and until after merging so no conflicts arise.

The ability to lock files is unfortunately only available to accounts that have been given Collaborator credentials. Instead of locking files yourself, have a Collaborator lock them in your stead. If you haven't already, join the [Discord Server](https://discordapp.com/invite/TCwy6De) and ask about getting files locked in the #index-dev channel.

The only files that we lock using `git lfs` are `.FStd` files (for FreeCAD), plus `.sch` and `.kicad_pcb` files for KiCAD.

**It's important to note that if you don't have the files locked before you start working, we might not be able to merge your work. Make sure to get any KiCAD or FreeCAD files locked before starting work.**

## Making a Change
Now that you've cloned your fork to your machine and have some files locked, it's time to get going! Make sure that your fork is up to date with the main repo (you can see how to do that [here](https://www.youtube.com/watch?v=deEYHVpE1c8&ab_channel=FaradayAcademy)). Checkout the relevant feature branch in your fork and go for it! Commit frequently with descriptive commit messages. Once you're finished, push up to your fork and file a Pull Request. Be sure to tag any relevant Issues that your PR is relevant to or solves.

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

### Standards
The following are standards that we adopt across the project. They help make the Index easier to build, reduce part count, and reduce cost.

**Mechanical**
* All parts are modeled separately in their own FCDStd file, and then put into a final assembly file.
* Stick to Metric unless absolutely necessary to do otherwise (eg. off the shelf part only has 1/4-20 threading available)
    * Use M3 and M5 hardware whenever possible. We use these across the build and keeping them standard reduces part count.
* Favor captive nuts as opposed to heat set inserts. They are easier to install, much cheaper, and much less likely to pull out.
* All custom parts should heavily consider printability in FDM. Try to allow parts to fit within a 150mm X 150mm X 150mm build volume. Design your parts around printing support-free.

**Electrical**
* 2-layer boards are standard. 4-layer boards are used if it truly is required for routing, power delivery, RF, or other specific reasons. Spending a bit more time to route a board is worth the saved cost for all the folks ordering them.
* Choose an SMD part instead of a THT part. This makes it easier to fabricate the board using a pick and place.
* All passives should be 0805, unless it is absolutely necessary to deviate. This is to aid in reliability of being picked and placed, but also so that folks can easily hand solder if they wish.
* For parts such as connectors, jacks, and other large parts, use a hybrid footprint. This means using a footprint that allows for both a THT and an SMD part to occupy the same space.
* If possible, use components that are already in the BOM to reduce unique part count.
* Ensure that any components added to the BOM have at least two sources that ship globally with large stock (Digikey, Mouser, LCSC are good ones to check).

## Full Workflow
1. Hop in the [Discord](https://discordapp.com/invite/TCwy6De) and chat about the changes you'd like to make.
2. Have one of the Collaborators lock the files you need to edit in your stead.
3. Ensure that [your fork is up to date with the main repo](https://www.youtube.com/watch?v=deEYHVpE1c8&ab_channel=FaradayAcademy).
4. Checkout the branch you'll be making edits to.
5. Make changes. Commit often.
6. Push your changes to your fork on Github.
7. File a Pull Request into the main repo's relevant feature branch.
8. Once merged, notify the Collaborator that locked the files you needed that the lock can be removed.
9. Close any issues that have been fixed by the merge.

# Working With Issues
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
