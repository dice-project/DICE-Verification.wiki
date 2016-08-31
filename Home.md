# <a name="home-top">DICE-Verification Tool (D-VerT)</a>

Welcome to the DICE-Verification wiki!

* [Introduction](#introduction)
* [Prerequisites](#prerequisites)
* [Installation](#installation)
    * [Client](#inst-client)
    * [Server](#inst-server)
* [Getting Started](#getting-started)
* [Change Log](#changelog)


## Introduction [![](https://github.com/dice-project/DICE-Verification/blob/master/docs/icons/back-to-top.ico)](#home-top)
The DICE Verification tool (D-VerT) allows the designers to specify the design of their data-intensive applications and to automatically run safety analysis on them exploiting formal verification techniques.
The tool is part of the DICE IDE. 


## <a name="prerequisites">Prerequisites</a> [![](https://github.com/dice-project/DICE-Verification/blob/master/docs/icons/back-to-top.ico)](#home-top)
* [Eclipse Neon](https://projects.eclipse.org/releases/neon)
* [Docker](https://docs.docker.com/engine/installation/)

## <a name="installation">Installation</a> [![](https://github.com/dice-project/DICE-Verification/blob/master/docs/icons/back-to-top.ico)](#home-top)
D-VerT has a Client-Server architecture: the client consists is distributed distributed as Eclipse plugin, while the server can be installed as a multi-container Docker application. 

#### <a name="inst-client">Client (Eclipse Plugin)</a>
In the Eclipse Menu bar, select `Help -> Install New Software...` and use <http://dice-project.github.io/DICE-Verification/updates>
#### <a name="inst-server">Server (multi-container Docker application)</a>
Get the `docker-compose.yml` from [here](https://raw.githubusercontent.com/franco-maroni/DICE-Verification/master/installation/docker-compose.yml) or clone the [DICE-Verification](https://github.com/dice-project/DICE-Verification) repository. From the directory same directory of the file, run the `docker-compose up` command to fetch the docker images and run the server application.

## <a name="getting-started">Getting Started</a>  [![](https://github.com/dice-project/DICE-Verification/blob/master/docs/icons/back-to-top.ico)](#home-top)
Here we provide a quick overview of the usage of D-VerT. 
Users define the design of data-intensive applications from the Papyrus modeling perspective. The figure below shows an example of design of a simple Storm topology in the Papyrus perspective. Storm topologies can be defined as DICE-Profiled UML class diagrams, in which each component of the application needs to be conveniently annotated. 
The class diagram is defined by simply dragging and dropping elements from the palette on the right side of the IDE. 


![Modeling example overview](https://github.com/dice-project/DICE-Verification/blob/master/docs/imgs/0-modeling_example_overview.png)

Each component is then configured in the `Properties` view at the bottom. The relevant settings to configure Storm topologies are: the `Name` of the component (located under the UML tab), the applied stereotype (`Profile` tab) and some of the specific parameters provided by the selected profile.
As described in the tool documentation, the relevant parameters for each spout are `parallelism` and `avgEmitRate`. Each bolt needs the configuration of `parallelism`, `alpha` (processing time) and `sigma` (kind of function performed).
Subscription of bolts to other components in the topology is specified by adding an association form the subscriber bolt to the subscribed component.
Figure below shows the configuration of bolt B1, whose `sigma` parameter is given the value of 2.


![Modeling Example - Setting parameters](https://github.com/dice-project/DICE-Verification/blob/master/docs/imgs/1-modeling_example_parameters.png)

Once the design of the application is complete, it is possible to configure the tool and run the verification steps below:

* from the Run button dropdown, select `Run configurations...`

![Select Run Configurations...](https://github.com/dice-project/DICE-Verification/blob/master/docs/imgs/2-select_run_configurations.png)

* Create new launch configuration of type `DICE Verification` as shown in the figure below

![New Launch Configuration](https://github.com/dice-project/DICE-Verification/blob/master/docs/imgs/3-new_launch_config.png)

* The launch configuration allows the user to define a set of parameters that will be given to the tool in order to run the verification task. As depicted in the figure below, the first parameter is the DICE-profiled UML model, that can be selected by browsing the workspace. It is possible to store some intermediate files in the workspace, such as the JSON file containing a compact representation of the data-intensive application. This can be done by simply selecting the checkbox and the location where to save the files.
Next, the user can select the time bound against which run the verification, the Zot plugin to be used and the bolts that will be monitored to detect possible unwanted behaviors.

![Launch Configuration Overview](https://github.com/dice-project/DICE-Verification/blob/master/docs/imgs/4-launch_config_overview.png)

* Once all the parameters are valued, it is possible to run the verification task by selecting the `Run`
 button. 
![Run Verification](https://github.com/dice-project/DICE-Verification/blob/master/docs/imgs/5-run_verification.png)

* The verification task is now running on the D-VerT server. A browser tab immediately opens in the DICE IDE, showing the DICE Server dashboard. The dashboard lists all the verification tasks running or already completed on the Server. D-VerT Server Dashboard is reachable by default at port 5000 of the server. In case of local instantiation of the server, simply open [`http://localhost:5000`](http://localhost:5000) on a browser to get to the D-VerT Server Dashboard.

![D-VerT Server Dashboard](https://github.com/dice-project/DICE-Verification/blob/master/docs/imgs/6-server_dashboard.png)
 



## <a name="changelog">Change Log</a> [![](https://github.com/dice-project/DICE-Verification/blob/master/docs/icons/back-to-top.ico)](#home-top)
All notable changes to this project will be documented in this section.

The format is based on [Keep a Changelog](http://keepachangelog.com/) 
and this project adheres to [Semantic Versioning](http://semver.org/).

### [Unreleased]
#### Added
* D-VerT server is now available as Docker multi-container application
* D-VerT Eclipse plugin now supports the new version of DICE Profile