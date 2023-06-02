IBPSA Modelica Working Group
============================

Date: May 02, 2023, 8:00 - 9:00 Pacific Times.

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

Modelica Conference paper

Modelica working group expert meeting Modelica conference 2023

PV collector, battery and electrical component models (Laura Maier)

Modular heat pump (Fabian Wüllhorst)

New state selection (Michael Wetter)

Equivalent borehole g functions (Massimo Cimmino)

Weekly schedule (Michael Wetter)

Radiation issue simulating over 1y (Ettore Zanetti)

Progress on pull requests, https://github.com/ibpsa/modelica-ibpsa/pulls


Participants
============

Jelger Jansen 
Filip Jorissen 
Alessandro Maccarini 
Michael Wetter 
Ettore Zanetti
Laura Maier 
Dre Helmns 
Fabian Wullhorst 
H. Casper Fu 
Kushagra Mathur 
Xu Han 


Minutes
=======

Expert meeting at Modelica conference 2023
--------------
Best option is the day after the conference (Thursday 12 Oct) in the morning. To be coordinated with BOPTEST.

Modelica paper
--------------


Michael was injured and cannot write, so paper will be submitted to journal and not to Modelica conference.

ATES model
----------

Alessandro gave a presentation on Aquifer Thermal Energy Storage (ATES) model that could included on the library.

Outcome of a master thesis.

Model initially developed in Matlab.

Working on Modelica implementation and on how to compute pressure drop.
Alessandro has data for pressure drop.
Massimo: look at permeability from ground water well pumping. "Leaky well function"


Next steps on ISO 13790 models
------------------------------

Models are now merged:
https://github.com/ibpsa/modelica-ibpsa/pull/1627

Michael suggested to better show the difference between ISO13790 and BESTEST, there is a paper but maybe add to the documentation some of the charts (examples from the python script to generate results for the buildings library).

No time to work in past month.

Mover models
------------

Make `SpeedControlled_Nrpm` obsolete, https://github.com/ibpsa/modelica-ibpsa/issues/1704
Michael suggesting to remove models that remove RPM as in input as they behave like [0 1]. IDEAS does not use those, to be checked with Aachen.

Filip to review.

PV collector, battery and electrical component models
-----------------------------------------------------

Laura close to pull request, she has some issues with cross checking the results (windows problem in getting reference results, in linux might work): https://github.com/ibpsa/modelica-ibpsa/issues/1575

No update. Currently working on Modelica conference paper with validation data.


Modular heat pump
-----------------

https://github.com/ibpsa/modelica-ibpsa/pull/1628.

Writing documentation and examples. Ready for the review (Michael or someone from simulation research group will carry out review).


New state selection
-------------------

https://github.com/ibpsa/modelica-ibpsa/issues/1412

Michael work on model initialization? Difference of pressure instead of absolute pressure (in theory is better, in numerical simulation it seems inconclusive it depends on the models, scaling seems to work better) Comparison speed vs accuracy? (speed and if models actually run). Maybe use bounded attribute of real variables.

Received update from OCT, ready to test.


Weekly schedule
---------------

https://github.com/ibpsa/modelica-ibpsa/pull/1602

It seems more involved than expected, since it requires handle string connectors division 0/0  on OpenModelica, in fluidflow models.
It still fails after OpenModelica update.

Simulating over 1y
------------------

https://github.com/ibpsa/modelica-ibpsa/issues/1716


Pull request merged into IBPSA


New action items
================

xxx

Previous action items
=====================
Expert meeting: Aim for Thursday, or for Monday morning. Half a day for expert meeting. Ideally don't overlap with BOPTEST.



