IBPSA Modelica Working Group
============================

Date: May 26, 2026, 7:00 - 8:00 Pacific Times.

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

Numerical robustness of flow networks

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

- Adhemar Araoz, University of Rio de Janeiro
- Anna Dell'Isola, KU Leuven
- Christoph Nytsch-Geusen, UdK Berlin
- Fabian Romer, RTWH Aachen
- Huang Guan, Texas A&M
- Victor Blacienkenski, Smith Group
- Michael Wetter, LBNL
- Yuhang Zhang, Texas A&M


Minutes
=======

Existing pull requests and issues
---------------------------------
See https://github.com/ibpsa/modelica-ibpsa/pulls
- Add nominal to integrator: https://github.com/ibpsa/modelica-ibpsa/pull/2109 (Anna to review)

High priority:
- Wind direction, https://github.com/ibpsa/modelica-ibpsa/issues/2068 (Michael to review.)

Antifreeze media
- Michael works on a refactoring to allow function calls.
  Requirement: Calling media properties from Modelica records.

Numerical robustness of flow networks
-------------------------------------

General discussion and feedback about issues that we face certain flow networks (including `FlowSystem` but also `DualFanDualDuct` from Buildings).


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
Antoine working on 4 pipe AWHP model for Buildings. He is close to finish development with PNNL and then the model will be merged to the Building master. He is implementing multidimensional tables in Buildings based on SDF library and coordinating with AixLib developers.

This is available as Buildings.Fluid.HeatPumps.ModularReversible.TableData2DLoadDepSHC, but not yet in IBPSA.

Victor raised need for 6 pipe water-water HP, as described in
https://github.com/lbl-srg/modelica-buildings/issues/3887

ATES model
----------

No discussion.

Mohammaed is validating model against detailed results from SEAWAT.
Regarding the low-order ATES model, Mohammed is currently finalizing the article. We expect to have a first draft ready shortly after Christmas (Michael, we will share it with you and the other co-authors at that point to gather your feedback). The article focuses on the verification/validation of the ATES Modelica model, and it consists of three main result sections:
• Comparison between the low-order Modelica model and SEAWAT without vertical heat transfer
• Comparison between the low-order Modelica model and SEAWAT including vertical heat transfer
• Comparison between the low-order Modelica model and measured data from the Bispebjerg ATES system


PV collector, battery and electrical component models
-----------------------------------------------------

Someone should step in a finishes given Laura’s may not have availability in incoming months.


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

AI updates
-------------------

No update.

New action items
================

Michael to move ZonedBorefields from Buildings to IBPSA.

Michael to update Antifreeze package, currently in revision in Buildings.

Ettore to send doodle for next meetings.

Previous action items
=====================

Review PR https://github.com/ibpsa/modelica-ibpsa/pull/2072.
This is merged.

Issue from kV units https://github.com/ibpsa/modelica-ibpsa/pull/2072 Jelger Jansen to make issue and reference.
This is merged.

American Modelica conference: https://modelica.org/events/american2026/ Papers due on May 15st (moved from May 1).