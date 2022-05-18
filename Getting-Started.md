This wiki contains the documentation for setting up the software side of the project. I have divided the wiki into several pages for clarity. Not all of the wiki pages may be necessary. For future groups who continue working on the project, we aim to have the Raspberry Pi and supporting harware all set up. If this is the case, then for data collection, the following steps should be taken:

1.  Familiarize yourselves with [how the system works](System%20Overview)

2.  Install the Shockline Software on the PC you want to collect data ([link to shockline software](https://www.anritsu.com/en-US/test-measurement/support/downloads/software/dwl18844))

3.  Clone the github repository onto that same PC ([see: "Cloning the Repository" on the main GitHub page](https://github.com/tnowak22/e50))

4.  Set up the python environment on the PC ([see here](Python%20PC))

    * ensure that you install the bonjour print services ([see: "Connecting Through Windows" at the bottom of this article](Gadget%20Mode))
    * once bonjour print services are installed, you will need to restart your PC

5.  Run the python script according to the usage page ([see here](/script/README.md))