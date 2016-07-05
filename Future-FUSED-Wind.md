Welcome to the fusedwind-dev wiki!

# Future FUSED-Wind

For the new version of FUSED-Wind, we are focusing on a few basic concepts:

1. a lighter weight interface with minimal to no openmdao.  

> perhaps there should be minimal to no code as well (e.g., just definitions) so that it could be used in other languages.  We would of course provide a Python interface to those definitions.

2. "batteries included" where functionality is provided by FUSED-Wind itself versus WISDEM, SEAM, etc

In addition, the new framework will harmonize as much as possible with the new IEA Wind Task 37 activities on guidelines, reference systems and benchmarks.

## Interfaces

### Guidelines
Each model class will specify some guidelines on how the model wrapper should be implemented to play nice together, to be swappable.
It would be the responsibility of the model developer to maker sure that their models satisfy the guidelines description.

### Test suite
All the models imported through fusedwind will be tested with unit tests to ensure that they comply to the interfaces. Developers will have to run all the tests related to their model type in order to get accepted as a fusedwind supported model.
Each model is required to have a dry-run feature which can instead of running a full analysis can read a set of results from a pre-computed dataset. 

On the longer term a suite of benchmarks will be built to report how the models perform on sets of externally defined test cases (e.g. from windbench.net or from the IEA task on systems engineering). FUSED-Wind will also regularly check that the model performs accordingly to the previous model versions on the benchmarks. 

### Inputs/Outputs objects
FUSED-Wind will define sets of I/O objects, most likely nested dictionaries that can be used to initialize problems, and used as input / output to a problem.
Those objects could also potentially be used to create the I/O of the openmdao components to facilitate the connection.



## Functionality

### Batteries included
FUSED-Wind includes the highest level groups/assemblies associated with collecting models together - so currently what is in the WISDEM repository (the turbine, lcoe, reference turbine directories) would be in FUSED-Wind; they are currently just assemblies that pull models together - they do not perform any computation.  Drawing this line is somewhat arbitrary, but it seems that it should apply for turbine analysis, plant flow analysis and then overall plant lcoe analysis.  Note: it could even apply at lower levels (i.e. rotor aero-structural analysis assemblies); we need to think carefully about where the line is for what is in a model and what should be in FUSED-Wind.

All the models compatible with FUSED-wind are imported through the `fusedwind` library.

```python
from fusedwind.aeroelastic import HAWC2, FAST, Bladed
from fusedwind.windpowerplant import GCLarsen, NOJensen, FLORIS, EllipSysWindPlant
```

under the hood fusedwind will itself install the necessary external libraries to import those models. It will be possible to specify during the installation to only install specific models.

e.g.
```bash
$ pip install fusedwind[aeroelastic]
```
or
```bash
$ pip install fusedwind[plantflow]
```

Maybe we could even do a plugin type of installation:

```bash
$ fusedwind install hawc2

Fetching: hawc2wrapper from fusedwind.windenergy.dtu.dk
Building wrapper..
hawc2 model is now installed in fusedwind.aeroelastic.
```

### Reference plants/turbines
fusedwind.org will host a library of reference plants and turbines. They will also be importable from fusedwind as objects:

```python
from fusedwind.plant.reference import NREL5MW, DTU10MW, V80
```

### Translators
Inspired from the OneWind concept, FUSED-Wind will provide tier translators. To move from a lower to higher fidelity, translating the inputs by using reference wind turbines, interpolation, and if needed standard design assemblies/problem associated to specific translation needs (e.g. recalibrating a controller, inferring the airfoil type, blade geometry). Translators might have different level of fidelity themselves according to the accuracy requirements

### Scripting
Scripts are used to take the high-level groups (what is currently in the WISDEM Turbine, LCOE directories) and adds the analysis layers to them.  In the advanced functionality of the future, the scripting will allow you to select an arbitrary collection of models of different fidelities and the proper translators will be added as needed to do translation across layers.

### GUI
The GUI becomes just that, the GUI, the functionality of actually creating the openmdao problems/analyses is done via the scripting layer.  The GUI allows for the selection of models of different levels and the creation of the analysis assembly in a visually appealing and clear way.

### Pre-post processing tools
Post-processing tools in particular for plotting, statistical analysis, processing loads results, etc.

### Docker containers
Pre-wired problems that need an input file to run, and produce an output file. They can run anywhere, can be added to other groups inside openMDAO through a REST interface. They can also be attached to a webGUI running in a different container through REST interface. They can produce graphics etc.. They can be hosted on public or private container repositories.
Some of them will be available on http://gui.fusedwind.org as toy examples. 

### MetaModels / Multifidelity 
FUSED-Wind will connect to repositories of metamodels, where scientists can archive their model run databases (e.g. Zenodo). These meta-models can then be automatically fetched and spawned up as FUSED-Wind models. Similarly, fusedwind will offer helper function to archive model runs as meta-models in a generic file formats, and can be used to automatically upload them to Zenodo for archiving.
Several meta-models can be aggregated into multi-fidelity meta-models using python or OpenMDAO libraries.
The Meta-model and multi-fidelity Meta-model classes will have the possibility to connect the corresponding models for on-demand refinement of the meta-models.

Example of archiving automatically in python scripts
```python
from fusedwind.tools import archive
archive(problem.recorder, "This is the simulation results of the DTU10MW_v2.0 done with hawc2 v11.1 with u=[4:2:25] and TI=[0.01, 0.05, 0.1]")
```

In bash
```bash
$ fusedwind archive hawc2_DTU10MW_simulations.hdf5 -m "This is the simulation results of the DTU10MW_v2.0 done with hawc2 v11.1 with u=[4:2:25] and TI=[0.01, 0.05, 0.1]"

uploading to Zenodo.org, using credential file $HOME/.zenodo
fetching DOI: DOI:10.5281/zenodo.27810
archive is now cached at: $HOME/.fusedwind/metamodels/doi/10.5281/zenodo.27810
```

Using the 
```python
from fusedwind.aeroelastic import MetaAero
hawc2_meta = MetaAero(doi='10.5281/zenodo.27810')
fast_meta = MeatAero(doi='10.5281/zenodo.27811')
multi_aero = CoKriging(models=[hawc2_meta, fast_meta])

# or alternatively
multi_aero = CoKriging(dois=['10.5281/zenodo.27810', '10.5281/zenodo.27811'])
```

