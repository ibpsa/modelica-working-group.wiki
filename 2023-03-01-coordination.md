IBPSA Modelica Working Group
============================

Date: March 1, 2022, 7:00 - 8:00 Pacific Times.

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

Miscellaneous

Casper will give brief tutorial on new fan model parametrization (Casper - Hongxiang Fu)

Next steps on ISO 13790 models (Alessandro Maccharini)

Mover models (Casper)

PV collector, battery and electrical component models (Laura Maier)

Modular heat pump (Fabian Wüllhorst)

New state selection (Michael Wetter)

Equivalent borehole g functions (Massimo Cimmino)

Weekly schedule (Michael, Dre)

Progress on pull requests, https://github.com/ibpsa/modelica-ibpsa/pulls


Participants
============

| xxx

Minutes
=======

Miscellaneous
-------------

Casper will give brief tutorial on new fan model parametrization.

Next steps on ISO 13790 models
------------------------------

Models are now merged:
https://github.com/ibpsa/modelica-ibpsa/pull/1627


Mover models
------------

Make `SpeedControlled_Nrpm` obsolete, https://github.com/ibpsa/modelica-ibpsa/issues/1704f

PV collector, battery and electrical component models
-----------------------------------------------------

Laura close to pull request, she has some issues with cross checking the results (windows problem in getting reference results, in linux might work): https://github.com/ibpsa/modelica-ibpsa/issues/1575


Modular heat pump
-----------------

https://github.com/ibpsa/modelica-ibpsa/pull/1628.

Different name for the “BlacBoxStarter”?
Update on example models (running times)?



New state selection
-------------------

https://github.com/ibpsa/modelica-ibpsa/issues/1412

Michael work on model initialization? Difference of pressure instead of absolute pressure (in theory is better, in numerical simulation it seems inconclusive it depends on the models, scaling seems to work better) Comparison speed vs accuracy? (speed and if models actually run). Maybe use bounded attribute of real variables.


Equivalent borehole g functions
-------------------------------

https://github.com/ibpsa/modelica-ibpsa/pull/1623
This is now merged.

Just passed the test, it scales better with borefields with large numers Massimo implemented. So it will be merged.


Weekly schedule
---------------

https://github.com/ibpsa/modelica-ibpsa/pull/1602

Move forward with merge (requires new OpenModelica image from Michael,
to be done soon as 0/0 division in OMC is about to be fixed).

Hot water profiles? (Dre)

New action items
================
Reviewers needed for Modelica 2023 https://2023.international.conference.modelica.org/. Joint paper from IBPSA Modelica working group?

Previous action items
=====================



