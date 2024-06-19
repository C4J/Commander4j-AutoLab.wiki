## Overview

AutoLab4j is a program which has been developed to enable automatic label printing based on a trigger signal from a modbus device.

It was created to compliment the Commander4j application but in theory could be used with other systems.

This application is quite similar in role to the [Commander4j LabelServer](https://github.com/C4J/Commander4j-LabelServer/wiki) program. The main difference is that AutoLab4j runs as a forground application with tray icon and has a visual component including a label preview, whereas the LabelServer program runs as a service and is normally run on a server.

AutoLab4j would typically be installed on a workstation next to the production line/labeller and as such you may have multiple copies running on a site. LabelServer handles mutiple printers from a central location but does not have any visual user interface.

The data used for the label is supplied in a CSV See [[Example CSV]].

The label template file is combined with the data to create the commands sent to the printer. See [[Example ZPL]]

There are four main sections to this document

* [[Example User Interface]]
* [Commander4j Configuration](https://github.com/C4J/Commander4j/wiki/Production-Lines-&-Labellers) (Link to Commander4j Wiki)
* Auto Labeller Installation
* [[Auto Labeller Configuration]]
* [[Operation of the application]]


<img width="1214" alt="AutoLab4j_3" src="https://github.com/C4J/Commander4j-AutoLab/assets/20553038/cce2d314-7519-4ebd-8575-de3451bfe598">



