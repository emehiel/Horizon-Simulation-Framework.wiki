### Adaptive Model Execution
**Project Lead - Ian Lunsford**

The HSF evaluates the user defined model at each simulation timestep to determine if the next task is a valid (schedulable) event.  This project will use machine learning to dynamically determine if the execution order of the model can be modified to reduce model evaluation time and hence decrease overall HSF runtime.

_Goals_
* Adaptively change model execution order
* Provide statistical information to user for further systems engineering requirements development

### Interplanetary Modeling Capability
**Project Lead - Trant Voris**

The HSF currently models the Earth environment (space and air).  This project will develop and implement interplanetary gravity models and other tools for the user modeling an interplanetary mission.

_Goals_
* Develop interplanetary gravity models
* Develop tools to model and analyze interplanetary trajectories and fly-bys
* Develop a baseline interplanetary mission for testing within the HSF

### Re-architecture of the HSF
**Project Lead - Morgan Yost**

Currently, HSF v2.3 is implemented in C++ and runs on the Windows command window.  The HSF uses Lua as a user scripting language.  To take advantage of the .Net framework, the team will re-architect and re-write the HSF code in C# with a Python user scripting interface.

_Goals_
* Implement the HSF in C#/IronPython

### Additional Projects
* Integrate with sysML (no magic) - Shaun Luther
* Integrate with sysML (Eclipse) - no lead
* Align HSF with Model Based System Engineering (MBSE) best practices - no lead