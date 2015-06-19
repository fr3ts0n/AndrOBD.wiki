Data customization: 
===================
Data customisation is a feature which I recommend be used by advanced
AndrOBD users only, because inconsistencies in customisation data may
create inconsistent output or even lead to a program crash. So, if you
know what you are doing, please play with it, but don't blame it on me
if you don't ;-)

Before modifying the files, please read the chapter 'Configuration data'
carefully.

Purpose: 
--------
The purpose of data customization is to allow users to:
-   add new custom PIDs / data items if they are not covered yet
-   use custom data conversions / scaling
-   overrule existing PIDs / data items / conversions
-   add new custom fault codes if they are not covered yet
-   overrule existing fault codes with custom descriptions


How to customize: 
-----------------
The customization is done by loading additional configuration data files
into the existing data model. These files have to be stored on your
device (i.e. /sdcard/com.fr3ts0n.ecu.gui.androbd/custom/) and may be
selected in the settings dialogue.

Template sample customisation files may be found here:
[https://github.com/fr3ts0n/AndrOBD/tree/master/customisation/templates](https://github.com/fr3ts0n/AndrOBD/tree/master/customisation/templates)

> Please note that - once configured - the files will be loaded at every
> program startup. In order to run the original data model again, you will
> have to clear it out of the configuration by aborting the file selection
> process for the corresponding setting.
