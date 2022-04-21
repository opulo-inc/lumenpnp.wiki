If you would like to contribute to the project, awesome! Here's how to get started:

# Getting Set Up
Aside from cloning the repository, there's a few things to install. We've chosen software that works totally cross-platform, so you should be able to contribute regardless of your OS:
* [KiCAD](https://kicad.org/download/)
    * We use KiCAD for all of our PCB designs. Install the latest stable release, not the nightly build.
* [FreeCAD](https://freecadweb.org/downloads.php)
    * FreeCAD is our mechanical CAD package. It's scriptability and offline support make it ideal for managing with git and automating tasks. Make sure to install the latest stable release. Install the A2plus and Fastener workbenches as well.
* [Visual Studio Code](https://code.visualstudio.com/#alt-downloads)
    * VS Code is an excellent IDE that we use for firmware development. Make sure to install the latest stable release.
* [PlatformIO VS Code Plugin](https://platformio.org/install/ide?install=vscode)
    * PlatformIO is a build system and debugger that installs on top of VS Code. This is what we use for compiling, debugging, and uploading firmware to the feeders and the motherboard.
* [Git LFS](https://git-lfs.github.com/)
    * We use Git LFS to make sure we don't have merge conflicts with KiCAD and FreeCAD files. Install it with the link and run `git lfs install` to set it up with your account.
* [Discord](https://discord.com/)
    * We use Discord to discuss changes and coordinate work. You can join the server using [this link](https://discordapp.com/invite/TCwy6De).

Once you have the relevant software installed, make a fork of the main Index repo. Then, clone the fork to your computer.

```git clone git@github.com:YOUR_USERNAME/index.git```

# Making a Contribution
The Index Github repo operates under a feature-branch methodology. This means that work for an enhancement or bug fix happens in a separate branch made specifically for that change (or series of changes). Individual contributors make changes in their forks, and merge them into the main repo's feature branch. Once the feature branch is done, it's then merged into master once it's complete. After the merge, the resultant commit is tagged with a new release number. A description of this git methodology can be found [here](https://blog.scottlowe.org/2015/01/27/using-fork-branch-git-workflow/).

## Locking
When working with text, git does an excellent job handling merging two separate versions of a file. However, we are using git to track CAD files where a merge process is much less simple. To solve this issue, we use Git LFS (Large File Storage).

Git LFS is a tool for tracking and managing large binary files using git. We use it mainly for the `lock` feature it provides. Merging KiCAD and FreeCAD files is technically possible given that they're stored in plaintext, but completely infeasible. To prevent the need to merge them, we instead have one person lock the source file before starting editing and until after merging so no conflicts arise.

The ability to lock files is unfortunately only available to accounts that have been given Collaborator credentials. Instead of locking files yourself, have a Collaborator lock them in your stead. If you haven't already, join the [Discord Server](https://discordapp.com/invite/TCwy6De) and ask about getting files locked in the #index-dev channel. If you do have Collaborator status on Github, you can lock individual files with `git lfs lock FILENAME --remote upstream` where "upstream" is the name of the remote for the official Index Machines repo, not your own fork. Locking your own fork doesn't show up for others, so be sure to lock the official repo. There's also a script in the root directory of the repo called `lfs.sh` that helps with bulk locking files. Run the script without arguments to see usage instructions. When running the script, always append `"--remote upstream"` to select the official remote, just like when locking manually.

First, notify the Discord server that you are (if you have the permissions) or would like to lock certain files to work on. After they are locked, make your edits and file a PR to a PCB uprev branch, or the `cad-staging` branch in the main repo (feature or bugfix branches with only code do not require locking; have a Contributor make a branch in the main repo for your edits if the branch does not already exist). Once your work has been merged into the main index repo, release the lock or have a Collaborator do it for you.

Even though you won't be locking files yourself, you still need Git LFS installed to view the files. Instead of storing the binary directly in the repo, Git LFS just stores a hash of the file in the repo, and puts the binary in a separate server. If you don't have LFS installed, some files might not be able to open properly. If you have it installed, Git LFS will take care of everything behind the scenes and your normal git commands will work as expected.

The only files that we lock using `git lfs` are `.FStd` files (for FreeCAD), plus `.sch` and `.kicad_pcb` files for KiCAD.

**It's important to note that if you don't have the files locked before you start working, we might not be able to merge your work. Make sure to get any KiCAD or FreeCAD files locked before starting work.**

## Branch Methodology
We are using Git for some things it's not designed to be used for, so we have a very considered branch methodology so that things can work well together. Please be sure to follow the guidelines below.

In general, we only ever merge to master from another branch in the Index repo. Do not file a pull request to the master branch.

### CAD
Locking files with Git LFS solves the problem of impossible merge conflicts, but if no one is allowed to touch those files until they're merged, that greatly blocks progress. To address this, we maintain a `cad-staging` branch. This branch is the equivalent of the Solidworks PDM Vault, where files can be checked in and out quickly and easily, and edits are pushed often. One person could lock a file, edit it, push it to the `cad-staging` branch, and unlock in a matter of minutes. Immediately, other folks can pull down those changes and make edits on the same file, not at all blocked by a PR that is still being validated. Once the `cad-staging` branch is ready for release all edited files are upreved, and it's merged into `master`, but not deleted. It is a perpetual branch upon which all CAD changes are made.

**All CAD changes must be made to the `cad-staging` branch.** If you're a contributor, commit directly to the branch. If you're not, have a Contributor lock the files for you, and file a PR from your fork to the `cad-staging` branch. Have the lock removed once your PR gets merged. If you're making a larger change that requires a code/PCB change along with the CAD, file a PR to the relevant feature branch with the PCB and code changes, and commit your CAD changes directly to `cad-staging`.

### PCBs
PCB progress is done in a branch dedicated to the next revision of the PCB (for example, a `mobo-rev04` branch). This branch is in the index-machines/index repository. If you're a contributor, lock the files you're working on, commit directly to the feature branch, then unlock them. If you're not, have a Contributor lock the files for you, make your edits, and file a PR from your fork to the relevant feature branch. When the board is validated and ready for release, the branch is merged into `master` and the feature branch is closed. Relevant code to the PCB change can also be included in this feature branch, but **not CAD changes**.

With PCB revision numbers, the first number dictates the board version, and the numbers after the decimal dictate component changes. For example, the REV 3 motherboard is the REV 3 PCB along with the components it was released with. The REV 3.1 motherboard **is the same REV 3 PCB**, but with different components. This goes for every PCB in the BOM.

### Code
Code is much, much easier to handle in git. Features or bugfixes get their own branch in the index-machines/index repo, and, just like with CAD and ECAD, Contributors can commit directly to the branch, folks that aren't can file a PR to that branch. **No CAD or ECAD changes should be in these branches.**

### Docs
Docs are also easy to handle in git! We use Hugo for our docs, which is all based on simple Markdown files. PRs can be made from your fork into the `doc` branch on the main repo.

## Making a Change
Now that you've cloned your fork to your machine and have some files locked, it's time to get going! Make sure that your fork is up to date with the main repo (you can see how to do that [here](https://www.youtube.com/watch?v=deEYHVpE1c8&ab_channel=FaradayAcademy)). Checkout the relevant feature branch in your fork and go for it! Commit frequently with descriptive commit messages. Once you're finished, push up to your fork and file a Pull Request. Be sure to tag any relevant Issues that your PR is relevant to or solves.

### Versioning
#### Part Numbers
Versioning for the Index and all of its parts is important for tracking which part versions are included in which build. Every component in the Index has a unique **part number**. All part numbers refer to a single component in the machine. A list of every part number in the project is in `parts.csv` in the root directory of this repo. Refer to this before adding a part number to ensure there are no repeats. You should have the `parts.csv` file locked when editing, and commit to the `cad-staging` branch. Product-specific parts should live within the product's dedicated folder. Parts that can be shared (like hardware, connectors, etc) are stored in the `lib` folder. The format for part numbers are as follows:

`PRT-0001-00`

where:
* `PRT` is a capital, three letter part type designator. This says what kind of part it is.
* `0001` is a part ID unique within the part type designator. For example, IJM-0001-00 and FDM-0001-00 are valid, unique part numbers.
* `00` is the revision. Any time there is a design change that gets merged into the Master branch, no matter how small, the revision number needs to be incremented. This only counts for actual changes in the design. Assembly instructions or vendor changes should not cause an uprev.

Below is a list of valid part type designators:
* OTS - Off The Shelf. Can be purchased directly from a vendor.
* CSM - Cut Sheet Metal. Lasercut or waterjet cut sheet metal part.
* FDM - Fused Deposition Modeling. A part printed on an FDM machine.
* PCB - Printed Circuit Board. Just references the actual board itself, not the components that populate it (which are considered OTS).

#### Build Numbers
There are also version numbers for releases, called **build numbers**. There's a release every time a feature or bugfix branch is merged into master, and there's a new tag on the `master` branch. Releases are tagged using a version number in the style of [semantic versioning](https://semver.org/), where, in part number `vA.B.C`:
- `A` uprevs indicate a large change in the project that could be backwards-compatibility breaking, or major releases with lots of significant updates. (eg. switching from voltage dividers to 1-Wire EEPROMs for feeder slot IDs. This changes things in lots of areas of the project, and is backwards compatibility breaking.)
- `B` uprevs indicate feature adds, large code reworks, CAD improvements, PCB revision releases, and other moderate changes. These are backwards compatible.
- `C` uprevs indicate small bug fixes, typos, or other small changes. 

### Standards
The following are standards that we adopt across the project. They help make the Index easier to build, reduce part count, and reduce cost.

**Mechanical**
* All parts are modeled separately in their own FCDStd file, and then put into a final assembly file.
* Stick to Metric unless absolutely necessary to do otherwise (eg. off the shelf part only has 1/4-20 threading available)
    * Use M3 and M5 hardware whenever possible. We use these across the build and keeping them standard reduces part count.
* Favor captive nuts as opposed to heat set inserts. They are easier to install, much cheaper, and much less likely to pull out.
* All custom parts should heavily consider printability in FDM. Try to allow parts to fit within a 150mm X 150mm X 150mm build volume. Design your parts around printing support-free.
* Ensure that any fonts used in your FreeCAD files use a **relative filepath.** Absolute filepaths will not work on other computers. Make sure you're only using fonts in the `/lib/fonts` folder in the repo.
* Every FDM part must have a ShapeString titled "PN" containing the part's Part Number, including revision (ex "FDM-0005-02"). This is so that the CI can automatically export the part with the correct name. First, go to the Draft workbench, and click the ShapeString icon. Click anywhere in the view window, and edit the Font File field with a relative path to the Roboto Mono font in the repo, the Size set to 5mm (if space allows), and the String with the part's Part Number. Select OK. Drag the ShapeString in the feature tree to be inside the part Body. Click on the ShapeString in the feature tree, and click on "Deactivated" next to the Map Mode property. Click the button with the ellipsis, click the face you'd like to attach the ShapeString to, and hit OK. Adjust its location and orientation on the face using the Attachment property, and rename it to "PN". If size permits, emboss the Part Number into the part 0.5mm.

**Electrical**
* 2-layer boards are standard. 4-layer boards are used if it truly is required for routing, power delivery, RF, or other specific reasons. Spending a bit more time to route a board is worth the saved cost for all the folks ordering them.
* Choose an SMD part instead of a THT part. This makes it easier to fabricate the board using a pick and place.
* All passives should be 0805, unless it is absolutely necessary to deviate. This is to aid in reliability of being picked and placed, but also so that folks can easily hand solder if they wish.
* For parts such as connectors, jacks, and other large parts, use a hybrid footprint if possible. This means using a footprint that allows for both a THT and an SMD part to occupy the same space.
* If possible, use components that are already in the BOM to reduce unique part count.
* Ensure that any components added to the BOM have at least two sources that ship globally with large stock (Digikey, Mouser, LCSC are good ones to check).
* Ensure that any footprint, symbol, etc files you use in a design are referenced using a **relative filepath.** Absolute filepaths will not work on other computers. Make sure you're only using files that are in the `/lib/kicad` folder in the repo.

## Full Workflow
1. Hop in the [Discord](https://discordapp.com/invite/TCwy6De) and chat about the changes you'd like to make. Be sure to include the issue number that your change will address. (No issue yet? Make one, and mention it when discussing in Discord.)
2. Have one of the Collaborators lock the files you need to edit in your stead.
3. Ensure that [your fork is up to date with the main repo](https://www.youtube.com/watch?v=deEYHVpE1c8&ab_channel=FaradayAcademy).
4. Checkout the branch you'll be making edits to. If it's a CAD change, make them to `cad-staging`. If it's PCB changes, make them to the relevant branch for that PCB uprev. If you're making code changes, have a Contributor add a feature branch for you if it does not already exist.
5. Make changes. Commit often.
6. Push your changes to your fork on Github.
7. If a Contributor, push your changes to the relevant branch. If not file a Pull Request into the main repo's relevant feature branch.
8. Once your work is in the main repo (through Contributor direct commit, or PR if not a Contributor), unlock the files (or have a Contributor do it for you).
9. Close any issues that have been fixed by your changes.

# Working With Issues
All feature requests, bugs, and planned enhancements are logged as Issues in Github. There are multiple different tags that we use to keep track of them. There are four types of tags:

**Product:**
These indicate which product the issue is relevant to. Choose `index pnp`, `mobo`, or `feeder`

**Type:**
These indicate if it's fixing an active problem, or an improvement. Either `bug` or `enhancement`

**Discipline:**
These indicate what skillset is required to complete the task. All relevant from the following should be chosen: `cad`, `code`, `pcb`, `automation`, or `documentation`

**Misc:**
These indicate an extra bit of info that can be helpful to filter by. `marlin` and `openpnp` are included because sorting by these tags can help bundle changes into the same PR for less interference with an existing project. `help wanted` and `good first issue` are helpful for folks looking to help contribute. `requires validation` and `discuss` indicate a bit of prototype, testing, or conversation needs to be done before work on the issue can begin. `wontfix` is for issues we've decided not to pursue. `duplicate` is for issues that already have an issue, and should be closed shortly after tagging as such.

# Documentation
For our docs site (docs.opulo.io), we use Hugo. To participate in docs development, follow the steps below:

1. Install an extend version of [Hugo](https://gohugo.io/). The first step of the [quickstart guide](https://gohugo.io/getting-started/quick-start/) is a good source.
1. Perform a recursive update of the repository.

   ```bash
   git submodule update --init --recursive
   ```

1. Navigate to the `doc` directory of the repository.
1. Start the Hugo server.

   ```bash
   hugo server --source .
   ```
1. Open the address [http://localhost:1313/index](http://localhost:1313/index) in your web browser to preview your documentation. You can now make changes to the source files, those changes will be live-reloaded in your browser.
1. Press CTRL+C to exit
