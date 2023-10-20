Agenda 
======

Date: October 12, 2023

Location: Energy Research Center, Mathieustraße 10, 50274 Aachen: https://goo.gl/maps/5kYKHy5eD4xbqoA87 Rooms 00.17 up to 00.21.

------------------------------------------------------------------------

Slides are available at
https://github.com/ibpsa/modelica-working-group/tree/main/meetings/2023-10-12-expert-meeting-aachen.

This meeting is in-person only.

------------------------------------------------------------------------

11:00 Lab tour

12:00 Lunch - Location: Energy Research Center, Mathieustraße 10, 50274 Aachen

13:00 Introduction of participants (all, 15 min)
 * Project sponsorship.

13:15 Recent updates in libraries that may be of interest to be moved to IBPSA (tentatively 10 to 15 min each)
 * Control Description Language (https://simulationresearch.lbl.gov/modelica/releases/v10.0.0/help/Buildings_Controls_OBC_CDL.html and ASHRAE Standard 223P https://www.ashrae.org/technical-resources/standards-and-guidelines/titles-purposes-and-scopes )
 * Discussions about others and future development, such as
   * thermal storage
   * better dynamic ground coupling of long (uninsulated) district pipes
   * CHP and organic Rankine cycle
   * more geothermal (horizontal loop, slinky loop, others)
   * enthalpy and energy recovery wheel
   * validation of models
   * more tutorials
   * preconfigured controls

14:15 OpenSCALING project (Lenord Oliver and Martin Otter)

14:30 Upcoming work plans, list of institutes who committed to contribute  (Michael Wetter)

14:45 Break

15:00 OpenModelica usability on existing libraries.
 * What is needed for wide usage?
 * What do teams contribute to OpenModelica?

15:30 Continuous integration pipeline for Modelica libraries (Fabian Wuellhorst, Michael Wetter)

15:45 Publications
* Text for acknowledgements section (https://github.com/ibpsa/modelica-working-group/wiki/Acknowledgement)
* Process to submit to https://ibpsa.github.io/modelica-working-group/publications.html
* Plans for future joint papers

16:00 Adjourn


Minutes
======
13:00 Introduction of participants (all, 15 min). 

| David Blum, LBNL | Dre Helmns, Harvey Mud College | Alessandro Maccarini, Allborg university
| Laura Maier, RTWH-Aachen | Michael Wetter. LBNL
| Ettore Zanetti, LBNL | Fabian Wullhorst, RWTH-Aachen
| Jelger Jansen, Ku Leuven | Matthias Van Hove, DTU
| Konstantin Filonenko, DTU | Filip Jorissen, BuiltTwins
| Rossella Alesci, Politenico di Milano | Davide Fop, Politecnico di Torino. 
| Dirk Zimmer, DLR | Francesco Casella, Politecnico di Milano. 
| Mariano Alejandro, LTX | Oliver Lenord, Bosch. 

 * Project sponsorship.  
META sponsored 5000 $ for the project maintenance and student scholarships.

 * Presentation on Control Description Language (https://simulationresearch.lbl.gov/modelica/releases/v10.0.0/help/Buildings_Controls_OBC_CDL.html and ASHRAE Standard 223P https://www.ashrae.org/technical-resources/standards-and-guidelines/titles-purposes-and-scopes ). 

Summary of discussion: CDL will be incorporated into IBPSA library, attention should be given to code duplication of existing control models.

 * Discussions about others and future development, such as
   * APPROVED
     * enthalpy and energy recovery wheel
     * validation of models
     * CDL integration
     * preconfigured controls
   * NEED MORE DISCUSSION
     * thermal storage
     * better dynamic ground coupling of long (uninsulated) district pipes
     * CHP and organic Rankine cycle
     * more geothermal (horizontal loop, slinky loop, others)

 
OpenSCALING project (Lenord Oliver and Martin Otter)

Scaling of Modelica across disciplines for large models and long simulation.
Highly flexible precompiled models.
UQ for large systems, carrying it from Modelica to SSP.
Built-in simulation for AI support.

Streamline standards from Modelica to eFMI, FMI and SSP.
Represent physics-enhanced Neural ODEs (PeNODEs).
Resource aware functions - based on hardware, can act as MPC or simpler implementation, supported all through eFMI. [visionary requirement]

Providing large examples would be a very important contribution.

Proposal from Oliver Lenord
have a series of session to have IBPSA MWG as a stakeholder to raise requirements
what are pain point in libraries and tools
set up repository with examples 
have updates 1/2 year

Kick-off meeting in November.
If interested in an advisory board work with Oliver Lenord to issue NDA contract.

Requirements
data source
large models (compilation, simulation, optimization, UQ)
provide library of models
computationally expensive ones
numerically problematic ones (see also https://ibpsa.github.io/modelica-challenge-problems/)

OpenModelica usability on existing libraries.

Increase community effort to raise issues. 
FMU 2.0 support working on polishing. FMU 3.0 will require full time employee 2-3 years. Try to add OpenModelica support into Modelica related proposals.  

OpenModelica will create a regression testing framework for MSL. It will be extended to Modelica Association endorsed open source libraries. Possibility for IBPSA and related libraries to have external regression testing.

Continuous integration pipeline for Modelica libraries (Fabian Wuellhorst, Michael Wetter). 
Easy Python tool setup by Fabian to setup CI testing. Continue discussion online while waiting for solution proposed by OM

Publications. 
Send them to Ettore (ezanetti@lbl.gov) for publication on the website.
* Text for acknowledgements section (https://github.com/ibpsa/modelica-working-group/wiki/Acknowledgement)
* Process to submit to https://ibpsa.github.io/modelica-working-group/publications.html
* Plans for future joint papers to be discussed online