IBPSA Modelica Working Group
============================

Date: February 14, 2025, 8:00 - 9:00 Pacific Times.

The purpose of this meeting is to coordinate the
Modelica IBPSA Working Group.




Meeting information
-------------------

Join from PC, Mac, Linux, iOS or Android: https://lbnl.zoom.us/my/mwetter

Or iPhone one-tap (US Toll):  +14086380968,6614042296# or +16465588656,6614042296#

Or Telephone:
    Dial: +1 408 638 0968 (US Toll) or +1 646 558 8656 (US Toll)
    Meeting ID: 661 404 2296
    International numbers available: https://lbnl.zoom.us/zoomconference?m=_h5BuJ686mPy3rWEyKf4NROxLaeOV5J8

Agenda
------

Fabian's presentation CI testing

Miscellanous (IBPSA Modelica Working Group Meeting at International Modelica Conference 2025)

Building Simulation 2025 Paper

BuildingsPy update

Geothermal models

Heat pumps

ATES model (Alessandro Maccarini)

PV collector, battery and electrical component models (Laura Maier)

Integration of new models into the library

OpenSCALING project updates



Progress on pull requests, https://github.com/ibpsa/modelica-ibpsa/pulls


Participants
============



| Michael Wetter, LBNL
| Ettore Zanetti, LBNL
| H. Casper Fu, LBNL
| Lucas Verleyen, KU Leuven
| Adhemar, Modelon
| Fabian Wüllhorst, RTWH Aachen
| Jelger Jansen, KU Leuven
| Victor Braciszewski, Smith Group




Minutes
=======


Fabian presentation
-------------------
Fabian showed an interesting continuous integration workflow for Modelica libraries. Main differences with Buildings implementation are:
- Works on windows computers (locally)
- Works with GitLab workflows
- Has interactive plots for debugging
One issue on LBNL side would be running CI tests automatically from within LBL network (automatically running pushed code is a no from LBNL IT)


Building Simulation 2025 Paper
---------------------------------
Manuscript finalized and submitted. BS2025 chairs looking for reviewers, reach out if you want to apply.


Release library
---------------

Make release 4.0.0. This release will have to wait for the new release of BuildingsPy (to be used for IBPSA 4.0.0 release).

Update to Dymola 2025x
----------------------

Michael to update CI testing.

BuildingsPy update
------------------

BuildingsPy will be updated to leverage new Dymola2025x feature that allows for simulation without the shadow windows openings making testing easier. See this BuildingsPy issue for more details [Issue590](https://github.com/lbl-srg/BuildingsPy/issues/590). 

CDL integration
---------------

Merged.


Geothermal models
-----------------

Is anyone working on
- inclined boreholes
- energy piles
- adding option for coaxial pipes to existing borehole/borefield models (check Buildings branch issue2906_iceStoDisCoo)

Massimo plans to first look into horizontal systems, with applications also to pipes.

Inclined boreholes is in discussion with Jianjun, will need different g-function calculations.

Massimo could help on reviewing coaxial pipes.
See also https://rygancorp.com/our-process/

Heat pumps
----------
Antoine working on 4 pipe AWHP model for Buildilgs. He is implementing multidimensional tables in Buildings based on SDF library and coordinating with AixLib developers.
Hard to find WWHP performance maps with high lift. Fabian developed a tool to extrapolate performance maps [vclibpy](https://github.com/RWTH-EBC/vclibpy) from compressor model simple cycle hypothesis. He will aim to give a presentation at one of the next meetings.



ATES model
----------

Alessandro had a meeting with TU Delft, where we agreed on a set of simulation cases that vary based on three parameters: injection temperature (5°C, 20°C, 40°C), building size (10 kW, 100 kW, 1000 kW), and storage cycle (daily, weekly, and seasonal). The TU Delft team is currently running these simulations using SEAWAT. Once they complete their task, we will compare their results with those obtained from the Modelica-based simplified model.

Mohammed will go to TU Delft to work on validation of the Modelica model.
Expected results before summer 2025.



PV collector, battery and electrical component models
-----------------------------------------------------

No updates.


Integration of new models into the library
-------------------

New models to be developed/integrate:
 * Discussions about others and future development, such as
   * APPROVED
     * enthalpy and energy recovery wheel (Oakridge national lab is working on a model for the Buildings that could be integrated)
     * validation of models (No updates)
     * preconfigured controls (No updates)
   * NEED MORE DISCUSSION
     * NEW: Zoned borefields (https://github.com/lbl-srg/modelica-buildings/pull/3812) (could be moved to IBPSA)
     * thermal storage (No updates)
     * better dynamic ground coupling of long district pipes (PR merged into Buildings, to be moved to IBPSA)
     * more geothermal (horizontal loop, slinky loop, others) (Massimo could look into specific modelling efforts that have been done by co-workers)

OpenSCALING project updates
-------------------

No update.

New action items
================

Work on pull request.


Previous action items
=====================

None.