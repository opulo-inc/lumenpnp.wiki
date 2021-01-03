### Should I build an Index?
It depends! If you are looking for a functional PnP that you can use for assembling your PCBAs, then probably not. If you're looking to help find bugs and be part of the development process, then heck yeah! There is still a lot of work to do to get designs optimal, information organized, and limitations determined. 

### Ok, I'll only build parts that are finished. What part is most complete?
All parts are likely to change. It's likely that any PCB you order or part you print will be out of date in a few months. It's also not guaranteed that any part of the project is completely functional. 

### So, when is it "done"?
If "done" means "no new updates," then hopefully never! Adding features and improving metrics can always be worked on. If "done" means "building this results in a working machine," then you should keep your eyes peeled for a 2.0 release. The 1.0 was to put everything online and have folks help out with the development process, but 2.0 will be a state where you could build it yourself and use it to make boards at home. If you're looking for a tool and not a project, I'd hang tight until that glorious 2.0 shines forth.

### Can you update the repo?
This repository is updated continuously. All work is pushed on a daily basis to the relevant feature branch. If you don't see updates in the repo, it's likely you're looking in master and the changes are in another branch.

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
