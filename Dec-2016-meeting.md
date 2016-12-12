FUSED-Wind Decisions
1)	Yaml based Wind I/O will be the new standard data format for FUSED Wind variable specifications
a.	Input and output specifications are handled by dictionaries.  Key definitions in dictionaries the same as key definitions in Wind I/O 
2)	Translating from dictionaries to OpenMDAO variables
a.	Create an agnostic model to take a dictionary and produce independent variable components (IndepVarComp) for OpenMDAO
b.	Replacing variable trees:
i.	For passing variable tree groups: No prefix/postfix for general promotion of redundant workflow components; instead likely provide autoconnect functions to prepend scope and connect to another scope (with optional list of subset of variables to connect)
ii.	For canonical grouping of like inputs: can use the formal OpenMDAO colons or can use an array where specific entries represent a specific variable
1.	In that case there is dic[type][instance][field] for instance with material:unix:rho (all of which definitions are defined in by wind i/o)
2.	May not want to group variables at all; leave it at the autoconnect level for everything
iii.	Can use meta-data of wind i/o to do a check on the type of wind i/o variable to ensure that it is the proper unique variable (i.e. if a thickness or angle, what is that of)
1.	A meta-variable to define grouping
2.	Need to figure out for a variable in a component where to go in the wind i/o large dictionary when its not fully qualified to still qualify itself
Action items
1)	Power curve test case:
a.	Wind I/O for blade aerodynamics
b.	Workflow set-up with OpenMDAO variable conventions agreed upon for blade_aero models
c.	Implement DTU 10 MW aerodynamic properties in Wind I/O
d.	Read in DTU 10 MW design to workflow and swap between HAWC_Stab2, HAWC2, FAST, RotorSE to generate power curve (3 aeroelastic and one aero code)
e.	Hook up with Basic AEP for AEP estimation

2)	Multiple power curve test cases
