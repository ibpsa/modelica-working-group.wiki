IBPSA Modelica Working Group
============================

Date: December 16, 2026, 8:00 - 9:00 Pacific Times.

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

Existing pull requests and issues

Model improvements

Geothermal models

Heat pumps

ATES model (Alessandro Maccarini)

PV collector, battery and electrical component models (Laura Maier)

Weather processing

Integration of new models into the library

OpenSCALING project updates

AI updates

Participants
============
- Michael Wetter, LBNL
- Joseph Araoz
- Alessandro Maccarini
- Anna Dell'Isola, KU Leuven
- Hubertus Temmuscheit
- Fabian Roemer, RTWH Aachen
- Victor Braciszeski, Smith group

Minutes
=======

Existing pull requests and issues
---------------------------------

[How do we address all the bugs found in fluid with reasonable effort ant time #2208](https://github.com/ibpsa/modelica-ibpsa/issues/2208)

[Ensure inverse of flow models are exact inverse functions #2203](https://github.com/ibpsa/modelica-ibpsa/pull/2203).
- In CI testing, Anna to review


[feat: add PVTCollectors package from IDEAS](https://github.com/ibpsa/modelica-ibpsa/pull/2160)
- Is this ready for review? Anna said Lone made PR to dev branch

[Corrected implementation of dynamic flow regime](https://github.com/ibpsa/modelica-ibpsa/pull/2090)
- [ ] Finish tasks

[Updated image to ubuntu-2604-omc:1.27.2-1](https://github.com/ibpsa/modelica-ibpsa/pull/2207)
- In CI testing, needs a reviewer

Model improvements
------------------

Equivalent air temperature calculation according to VDI 6007 (https://github.com/ibpsa/modelica-ibpsa/issues/2183)
Fabian will take a look.

Discuss review process of equations and documentation.

Release library
---------------

Make release 4.0.0. This release will have to wait for the new release of BuildingsPy (to be used for IBPSA 4.0.0 release).


Geothermal models
-----------------

Christoph has projects that may lead to measurement data for further validation.
No other discussions.

Possibility to add measurement points in g-function borefield models.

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
Antoine developed 4 pipe AWHP model for Buildings.
This is available as Buildings.Fluid.HeatPumps.ModularReversible.TableData2DLoadDepSHC, but not yet in IBPSA.

Victor raised need for 6 pipe water-water HP, as described in
https://github.com/lbl-srg/modelica-buildings/issues/3887
This is worked on by Antoine this calendar year.

ATES model
----------

Verification model is close to submission.

PV collector, battery and electrical component models
-----------------------------------------------------

Someone should step in a finishes given Laura’s may not have availability in incoming months.


Integration of new models into the library
-------------------

New models to be developed/integrate:
 * Discussions about others and future development, such as
   * APPROVED
     * enthalpy and energy recovery wheel (Oakridge national lab is working on a model for the Buildings that could be integrated)
       -- Done, available now as IBPSA.Fluid.HeatExchangers.ThermalWheels
     * Zoned borefields (https://github.com/ibpsa/modelica-ibpsa/pull/2196) (in CI testing)
     * validation of models (No updates)
     * preconfigured controls (No updates)
   * NEED MORE DISCUSSION
     * thermal storage (No updates)
     * better dynamic ground coupling of long district pipes (PR merged into Buildings, to be moved to IBPSA)
     * more geothermal (horizontal loop, slinky loop, others) (Massimo could look into specific modelling efforts that have been done by co-workers)

OpenSCALING project updates
-------------------

No update.

AI updates
-------------------

No update.

New action items
================


Michael to move Buildings.Fluid.HeatExchangers.ThermalWheels to IBPSA.

Previous action items
=====================

Michael to move ZonedBorefields from Buildings to IBPSA.

Michael to update Antifreeze package, currently in revision in Buildings.
