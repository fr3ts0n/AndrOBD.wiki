# Design: AndrOBD extension plugin framework

This document describes the concept of a generic extension plugin framework for AndrOBD application.

In order to keep the AndrOBD app rather small and easy, any functional extension to AndrOBD shall be realized as independent plugin to the AndrOBD main app.

<span id="anchor"></span>Requirements:
======================================

1.  Extension plugins shall be installable as a separate apk package.
2.  Extension plugins shall NOT be executable as stand alone application.
3.  Extension plugin packages shall be invoked and utilized by the AndrOBD application.
4.  The operation of AndrOBD shall NOT be dependent on the existence of extension plugin packages.
5.  All configuration activity concerning the extended functionality shall be handled by extension plugins package.
6.  All storage of configuration settings concerning the extended functionality shall be handled by extension plugins package.
7.  Communication between AndrOBD and the installed plugins shall use the common Android system mechanisms.
8.  AndrOBD shall identify all existing extensions at application startup.
9.  AndrOBD shall allow to enable / disable identified extension plugins.
10. AndrOBD shall allow to initiate a configuration method / dialog for each extension plugin. (if applicable)
11. AndrOBD shall allow to manually initiate the execution of the extension plugin's intended action. (if applicable)
12. AndrOBD shall allow processing and display of additional data items received by the extension plugin. (if applicable)

<span id="anchor-1"></span>Architecture
=======================================

<span id="anchor-2"></span>Overview
-----------------------------------

<!-- @startuml

skinparam componentStyle uml2

set namespaceSeparator ::

package com.fr3ts0n.androbd.plugin {

 abstract class Plugin {

 }

 class PluginHandler {

 }

}

package HostApplication &lt;&lt;cloud&gt;&gt; {

 package AndrOBD {

 class MainActivity {

 }

 class SettingsActivity {

 }

 }

}

PluginHandler \*- MainActivity

SettingsActivity -o MainActivity

package Plugins &lt;&lt;cloud&gt;&gt; {

package "xx.yy.csvlogger" as cvslogger {

 class CsvLoggerPlugin {

 }

 Plugin &lt;|-- CsvLoggerPlugin

}

package "aa.bb.cc.mqttpublisher" as mqttpublisher {

 class MqttPublisherPlugin {

 }

 Plugin &lt;|-- MqttPublisherPlugin

}

}

 -->

<img src="./Pictures/100000000000034B00000140FC20DF1B1A93F44B.png" width="642" height="243" />

<!--

 @enduml -->

<span id="anchor-3"></span>Plugin support package
-------------------------------------------------

All classes and interfaces of the plugin framework shall be located in the package:

-   com.fr3ts0n.androbd.plugin

The package shall contain:

-   Generic plugin interfaces
-   Plugin abstract implementation classes
-   Host application (AndrOBD) plugin handler classes

<span id="anchor-4"></span>Host application
-------------------------------------------

The host application (AndrOBD) shall use- and adapt to the plugin handler class:

-   com.fr3ts0n.androbd.plugin.PluginHandler

<span id="anchor-5"></span>Extension plugins
--------------------------------------------

AndrOBD extension plugin implementations shall be located it their corresponding target packages.

In order to implement above requirements, AndrOBD extension plugins shall extend the abstract class:

-   com.fr3ts0n.androbd.plugin.Plugin.

<span id="anchor-6"></span>Design
=================================

<span id="anchor-7"></span>Extension plugins
--------------------------------------------

### <span id="anchor-8"></span>Identification of plugins

Every extension plugin shall identify itself with a response to a system broadcast intent of:

-   com.fr3ts0n.androbd.plugin.Plugin.IDENTIFY

#### <span id="anchor-9"></span>Actions:

##### <span id="anchor-10"></span>IDENTIFY:

This request shall contain following information of the host application:

-   NAME: Name
-   VERSION: Version
-   CLASS: Fully qualified class name
-   FEATURES: Supported features (Bitmask)
-   DESCR: Brief description of the extension plugin
-   COPYRIGHT: Information about Author/Copyright
-   LICENSE: Information about license

The response to this intent shall contain the identical information of the responding extension plugin.

<!-- @startuml

actor User

control AndrOBD

box “Plugins“ \#lightgreen

 control Extension1

 control ExtensionN

end box

User -&gt; AndrOBD : Start

AndrOBD --x Extension1 : Broadcast IDENTIFY (Name, Class, Features, Description … )

AndrOBD &lt;- Extension1 : IDENTIFY (Name, Class, Features, Description … )

AndrOBD &lt;- ExtensionN : IDENTIFY (Name, Class, Features, Description … )

 -->

<img src="./Pictures/100000000000029300000140A644E5272BD4E8D1.png" width="642" height="312" />

<!--

 @enduml -->

### <span id="anchor-11"></span>Features of plugins

The very central part of the plugin framework is the [Identification of plugins](#anchor-8) and the corresponding features which are supported by each extension.

Therefore the identification method includes the exchange of a value FEATURES, which is a bit-masked integer value.

Each supported feature is indicated by a bit value of 1 within the reported feature bitmask. All combinations of supported features shall be possible.

Following features are currently defined:

<table>
<tbody>
<tr class="odd">
<td>0</td>
<td><a href="#anchor-12">PLUGIN_CONFIG</a></td>
<td>Configuration of extension supported</td>
<td>CONFIGURE</td>
</tr>
<tr class="even">
<td>1</td>
<td><a href="#anchor-13">MANUAL_ACTION</a></td>
<td>Manual trigger of intended action supported</td>
<td>ACTION</td>
</tr>
<tr class="odd">
<td>2</td>
<td><a href="#anchor-14">DATA_UPDATE</a></td>
<td>Host application shall send data updates to extension</td>
<td>DATALIST<br />
DATA</td>
</tr>
<tr class="even">
<td>3</td>
<td><a href="#anchor-15">DATA_PROVISION</a></td>
<td>Extension will provide data updates to host application</td>
<td>DATALIST<br />
DATA</td>
</tr>
</tbody>
</table>

#### <span id="anchor-12"></span>PLUGIN\_CONFIG

This feature bit bit indicates that the plugin supports a configuration (dialog) to adjust all necessary parameters

This feature contains handling of following intended action notifications:

-   com.fr3ts0n.androbd.plugin.Plugin.CONFIGURE

##### <span id="anchor-16"></span>Actions:

###### <span id="anchor-17"></span>CONFIGURE

On user request AndrOBD shall send an intent for action CONFIGURE to Extension plugins in order to trigger the configuration methods of Extension plugins .

On action request CONFIGURE Extension plugins plugin shall invoke it‘s configuration dialog / methods to allow configuration of all necessary parameters for it‘s operation.

<!-- @startuml

actor User

control AndrOBD

entity Vehicle

box “Plugins“ \#lightgreen

 control Extension1

 control ExtensionN

end box

alt Extension enabled?

 alt Feature supported?

 User -&gt; AndrOBD : Configure Extension1

 AndrOBD -&gt; Extension1 : CONFIGURE

 Extension1 -&gt; Extension1 : Invoke configuration

 end

end

…

alt Extension enabled?

 alt Feature supported?

 User -&gt; AndrOBD : Configure ExtensionN

 AndrOBD -&gt; ExtensionN : CONFIGURE

 ExtensionN -&gt; ExtensionN : Invoke configuration

 end

end

 -->

<img src="./Pictures/10000000000002B80000022CD78E2B7A4567FF98.png" width="642" height="513" />

<!--

 @enduml -->

#### <span id="anchor-13"></span>MANUAL\_ACTION

The extension plugin supports a manual trigger of it's intended action (in example: publishing received measurements to a server, logging a CSV line of received data, etc.)

This feature contains handling of following intended action notifications:

-   com.fr3ts0n.androbd.plugin.Plugin.ACTION
    Manual trigger the intended action of the extension plugin

##### <span id="anchor-18"></span>Actions:

###### <span id="anchor-19"></span>ACTION

On user request AndrOBD shall send an intent for action ACTION to extension plugins in order to manually trigger the intended action of extension plugins.

On action request ACTION extension plugins shall invoke it‘s intended action methods to allow the action to be performed on manual trigger.

<!-- @startuml

actor User

control AndrOBD

entity Vehicle

box “Plugins“ \#lightgreen

 control Extension1

 control ExtensionN

end box

alt Extension enabled?

 alt Feature supported?

 User -&gt; AndrOBD : Select Extension1 ACTION

 AndrOBD -&gt; Extension1 : ACTION

 Extension1 -&gt; Extension1 : perform intended action

 end

end

 -->

<img src="./Pictures/10000000000002770000016E649266A4E5314B62.png" width="630" height="366" />

<!--

 @enduml -->

#### <span id="anchor-14"></span>DATA\_UPDATE

The plugin supports handling of data item list and data value updates.

This feature contains handling of following intended action notifications:

-   com.fr3ts0n.androbd.plugin.Plugin.DATALIST
    Notification of available data items in current service
-   com.fr3ts0n.androbd.plugin.Plugin.DATA
    Notification of data value updates

##### <span id="anchor-20"></span>Actions

###### <span id="anchor-21"></span>DATALIST

Data item list notification shall contain following information for each data item:

-   Name: Textual unique mnemonic name of data item
-   SVC: OBD service identification
-   PID: OBD PID identification of data item
-   Description: Textual description of data item
-   Units: Physical units of measurement value

###### <span id="anchor-22"></span>DATA

Data item updates shall contain following information:

-   <span id="anchor-23"></span>Name: Textual unique mnemonic name of data item
-   Value: Textual representation of data item value

AndrOBD notifies each (activated) extension of data item updates if this feature is supported

All data item updates shall be reported un-filtered.

If any data filtering, aggregation, statistics or any other post-processing of the data is necessary for the function of Extension plugins , it shall be handled by Extension plugins plugin itself.

<!-- @startuml

actor User

control AndrOBD

entity Vehicle

box “Plugins“ \#lightgreen

 control Extension1

 control ExtensionN

end box

User -&gt; AndrOBD : OBD Data display

AndrOBD -&gt; Vehicle : OBD PID request

AndrOBD &lt;-- Vehicle : supported OBD PIDs

AndrOBD -&gt; AndrOBD : process list of PIDs

loop Extensions

 alt Extension enabled?

 alt Feature supported?

 AndrOBD -&gt; Extension1 : DATALIST

 Extension1 -&gt; Extension1 : process DATALIST

 end

 end

 …

 alt Extension enabled?

 alt Feature supported?

 AndrOBD -&gt; ExtensionN : DATALIST

 ExtensionN -&gt; ExtensionN : process DATALIST

 end

 end

end

loop

 AndrOBD -&gt; Vehicle : OBD data request

 AndrOBD &lt;-- Vehicle : OBD data response

 AndrOBD -&gt; AndrOBD : process OBD

 loop Extensions

 alt Extension enabled?

 alt Feature supported?

 AndrOBD -&gt; Extension1 : DATA

 Extension1 -&gt; Extension1 : process DATA

 end

 end

 …

 alt Extension enabled?

 alt Feature supported?

 AndrOBD -&gt; ExtensionN : DATA

 ExtensionN -&gt; ExtensionN : process DATA

 end

 end

 end

end

 -->

<img src="./Pictures/10000000000002BC0000045D8616BE183D401A44.png" width="608" height="971" />

<!--

 @enduml -->

#### <span id="anchor-15"></span>DATA\_PROVISION

This feature bit indicates that the extension plugin is capable of providing additional data to be displayed by the application.

This data provisioning works similar to the DATA\_UPDATE feature, but into the opposite direction:

-   Data updates are provided by the extension plugin.
    indicated by DATA\_PROVISION feature support of extension plugin.
-   Data updates are processed by the host application.
    indicated by DATA\_UPDATE feature support of the host application.

This feature uses identical intent actions and data formats as the DATA\_UPDATE feature, but into the opposite direction.

-   com.fr3ts0n.androbd.plugin.Plugin.DATALIST
    Notification of available data items
-   com.fr3ts0n.androbd.plugin.Plugin.DATA
    Notification of data value updates

DATA\_PROVISION intents shall be sent by the extension plugin only, if the host application indicated the DATA\_UPDATE feature to be supported!

##### <span id="anchor-24"></span>Actions

###### <span id="anchor-25"></span>DATALIST

Data item list notification shall contain following information for each data item:

-   Name: Textual unique mnemonic name of data item
-   SVC: OBD service identification (may be NULL)
-   PID: OBD PID identification of data item (may be NULL)
-   Description: Textual description of data item
-   Units: Physical units of measurement value

###### <span id="anchor-26"></span>DATA

Data item updates shall contain following information:

-   <span id="anchor-27"></span>Name: Textual unique mnemonic name of data item
-   Value: Textual representation of data item value

<!-- @startuml

actor User

control AndrOBD

entity Vehicle

box “Plugins“ \#lightgreen

 control Extension1

 control ExtensionN

end box

alt Extension enabled?

 alt Feature supported?

 ExtensionN -&gt; AndrOBD : DATALIST (NAME, DESCR, UNITS, … )

 AndrOBD -&gt; AndrOBD : Process data list

 AndrOBD --&gt; User : Display new items

 …

 loop While extension running

 ExtensionN -&gt; AndrOBD : DATA (NAME, VALUE )

 AndrOBD -&gt; AndrOBD : Process data update

 AndrOBD --&gt; User : Display updated data

 end

 end

end

 -->

<img src="./Pictures/10000000000002760000020DCAA2D74600538FED.png" width="630" height="525" />

<!--

 @enduml -->

<span id="anchor-28"></span>Host application (AndrOBD)
------------------------------------------------------

### <span id="anchor-29"></span>Plugin handler

AndrOBD shall implement a handler to handle a indefinite number of extension plugins.

AndrOBD shall identify all installed extension plugins by sending a broadcast intent for action:
com.fr3ts0n.androbd.plugin.Plugin.IDENTIFY

AndrOBD shall collect the response information to this request and visualize the existence of the identified plugins.

AndrOBD shall allow to enable / disable usage of each identified plugin

AndrOBD shall analyze the reported features of each identified extension plugin to distinguish:

-   Allow trigger of configuration of the extensions
-   Allow trigger of manual execution of the intended action.
-   What intents to be sent to the extension plugin.
-   Expect reception of incoming data updates

AndrOBD shall send data updates to each extension which indicated support of this feature
