In the Index Github repo, any commit to master is a valid build (starting with version 2.0). All parts, PCBs, firmware builds, and config files are compatible within that commit. All part numbers included in a build are listed in `version.json`.

Because of this, versioning for the Index and all of its parts is important for tracking which part versions are included in which build. Every component in the Index has a unique **part number**. All part numbers refer to a single component in the machine. The format for part numbers are as follows:

`PRT-0001-00`

where:
* `PRT` is a capital, three letter part type designator. This says what kind of part it is.
* `0001` is a part ID unique within the part type designator. For example, IJM-0001-00 and FDM-0001-00 are valid, unique part numbers.
* `00` is the revision. Any time there is a design change, no matter how small, the revision number needs to be incremented. This only counts for actual changes in the design. Assembly instructions or vendor changes should not cause an uprev.

Below is a list of valid part type designators:
* OTS - Off The Shelf. Can be purchased directly from a vendor.
* FDM - Fused Deposition Modeling. A part printed on an FDM machine.
* PCB - Printed Circuit Board. Just references the actual board itself, not the components that populate it (which are considered OTS).


