IBPSA Modelica Working Group
============================

Date: October 19, 2026, 8:00 - 9:00 Pacific Times.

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
Antoine Gautier (Solamen) will present: see the slides posted at https://github.com/lbl-srg/modelica-buildings/issues/3759#issuecomment-6287124561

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
- Lone Meertens
- Alessandro Maccarini
- Anna Dell'Isola
- Christoph Nytsch-Geusen
- Fabian Roemer
- Carlos Quaiala

Minutes
=======

Antoine presentation
---------------------------------

Existing pull requests and issues
---------------------------------
See https://github.com/ibpsa/modelica-ibpsa/pulls

6 PRs need review.

Release library
---------------

Make release 4.0.0. This release will have to wait for the new release of BuildingsPy (to be used for IBPSA 4.0.0 release).


Geothermal models
-----------------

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
Antoine working on 4 pipe AWHP model for Buildings. He is close to finish development with PNNL and then the model will be merged to the Building master. He is implementing multidimensional tables in Buildings based on SDF library and coordinating with AixLib developers.

This is available as Buildings.Fluid.HeatPumps.ModularReversible.TableData2DLoadDepSHC, but not yet in IBPSA.

Victor raised need for 6 pipe water-water HP, as described in
https://github.com/lbl-srg/modelica-buildings/issues/3887
Antoine will work on this through an LBL task.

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
     * validation of models (No updates)
     * preconfigured controls (No updates)
   * NEED MORE DISCUSSION
     * thermal storage (No updates)
     * better dynamic ground coupling of long district pipes (PR merged into Buildings, to be moved to IBPSA)
     * more geothermal (horizontal loop, slinky loop, others) (Massimo could look into specific modelling efforts that have been done by co-workers)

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