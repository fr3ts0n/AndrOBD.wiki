# Data display customization

The display of OBD data items is automatically preset to:
- Data item color based on OBD PID
- Data MIN/MAX display range based on
  - PID data range / resolution
  - Static csv configuration (pids.csv)
- Data request update period
  - Static csv configuration (pids.csv)

## Customization dialog

Since AndrOBD version V2.5.0 following display parameters of each data item can be customized/personalized at program runtime. 
- Display color
- Display MIN/MAX data range
- Data request update period

Selected customization values are stored within the program preferences and re-used for further app runs.

### How to customize ...

Data display customisation can be selected by **long pressing the gauge display** of a single data item. The customisation dialog allows you to select the MIN/MAX display range and display color of seleted data item

![Gauge display](./Pictures/GaugeDisplay.png)
![Gauge display](./Pictures/CustomizeDisplay.png)

# Data customization

Data customisation is a feature which I recommend be used by advanced
AndrOBD users only, because inconsistencies in customisation data may
create inconsistent output or even lead to a program crash. So, if you
know what you are doing, please play with it, but don't blame it on me
if you don't ;-)

Before modifying the files, please read the chapter [Data model](OBD-Data-model)
carefully.

## Purpose

The purpose of data customization is to allow users to:

- add new custom PIDs / data items if they are not covered yet
- use custom data conversions / scaling
- overrule existing PIDs / data items / conversions
- add new custom fault codes if they are not covered yet
- overrule existing fault codes with custom descriptions

## How to customize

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
