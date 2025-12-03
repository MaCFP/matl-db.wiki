The Matl-DB database is organized around specific specific materials of interest to the fire modeling community. 'MaCFP-PMMA' was first studied at the 2021 MaCFP-2 Workshop. 'MaCFP-Wood' was first studied at the 2026 MaCFP-4 Workshop. 

Each material has a directory at the root level of the database. Experimental measurements (data) for property calibration saved in these folders is the life blood of the database. 

At the same root level are folders containing: 
1. Summary documents of workshop results, 
2. Scripts for analysis of measurement data, and 
3. [Verification Data]: i.e., numerical results that can be used for verification and code-to-code comparison of computational pyrolysis solvers.

## Directory Structure

```
+---Documents
+---PMMA
|   +---Calibration_Data
|       +---INSTITUTION 1
|       +---INSTITUTION 2
|   +---Calibration_Results
|   +---Computational_Data
|   +---Material_Properties
|   +---Validation_Data
|   +---Validation_Results
+---Scripts
+---Verification
+---Wood
|   +---Calibration_Data
|   +---Material_Properties
```
## Material Folders (PMMA or Wood)
Under each material folder are several subdirectories; let's consider the at the PMMA folder as an example.

### Calibration_Data
This folder stores experimental measurements (e.g., TGA, DSC, Cone Calorimeter) that can be used for pyrolysis model calibration (i.e., material property determination). All measurement data from each institution is organized in a single folder with their respective 'INSTITUTE' name. 

All measurement data needs to be stored in simple comma-delimited, ascii text files. Use one or two lines for column headers. Column labels are standardized: short but descriptive and unique.

For each datafile, unique file naming conventions identify: 
1. The institute that performed the experiments
2. The experimental apparatus used
3. Key test conditions (e.g., incident heat flux, sample orientation, heating rate, or gaseous conditions). Measurement data from repeated experiments is saved and submitted as separate files, numbered sequentially.

Each dataset must also include a Markdown text file (README.md) that provides: a description of the calibration approach, sample preparation, test setup/conditions, and measurement types obtained for all experiments. See Section 4.3 of the  [Guidelines for Participation](https://github.com/MaCFP/macfp-db/releases/tag/macfp-4.0) document for details on what information should be included in this file.


### Calibration Results

This folder holds numerical results (i.e., model predictions of material thermal decomposition behavior) that demonstrate proof of model calibration accuracy (i.e., how well does a model reproduce experimentally measured calibration/target data?).

### Computational Results

This folder holds model predictions of sample decomposition in response to well-defined zero- and one-dimensional heating scenarios.

Note: these idealized simulations should NOT be considered as verification or validation cases. Rather, they represent well-defined scenarios that can be used to assess the relative similarities or differences in predicted material response (when heated in fire-like conditions) when extrapolating to a space beyond model calibration conditions. Further analysis of these simulation results may provide insight into the underlying reasons for observed differences.

### Material_Properties
## PMMA Material Properties

This folder holds calibrated pyrolysis models (i.e., material property datasets) and relevant metadata that identifies how these models were developed. These properties include:
* **Degradation Kinetics**: 
* **Thermodynamic Properties**: 
* **Transport/Radiation Properties**: 

Each dataset must also include a Markdown text file (README.md) that provides a description (written and corresponding governing equations) of
the participant’s proposed reaction mechanism as well as the method of determination of
associated kinetic parameters and material properties

Subfolders are used to organized material property sets submitted in different years to different MaCFP Workshops.

### Validation_Data
In preparation for the MaCFP-3 Workshop (Oct. 2023), a pyrolysis model validation exercise was defined  to identify the most accurate material property set(s) for use in MaCFP-3 fire growth simulation This folder contains experimental Measurements (sample mass loss and back surface temperature rise during anaerobic gasification of PMMA under external thermal radiation) for this exercise.

### Validation_Results
This folder holds model predictions of sample decomposition in response to well-defined heating at incident heat fluxes of 25 kW m-2 and 50 kW m-2 in the NIST Gasification Apparatus. These results demonstrate the ability of proposed material property sets to predict measured material decomposition behavior (used for model validation)

Note: these simulations may be considered as validation cases as material properties were independently calibrated based on measurement data obtained in other heating/environmental conditions in different apparatus (see: Calibration_Data).

## Documents
This directory contains the LaTeX files and associated figures needed to make Workshop Proceedings and related reports (focus: Condensed Phase Phenomena).PDF copies of these reports are available on the Releases Pages.

IMPORTANT: Put BibTeX references to any papers in the https://github.com/MaCFP/matl-db/tree/master/matl-db_refs.bib file (discussed below).  This will make life easy for those who wish to cite the work done by this workshop.

### SCRIPT_FIGURES
This is an empty folder used by the processing scripts.  After you run the processing scripts, look here for the plots.

## Scripts
This folder contains all scripts needed to analyze measurement data and material property information submitted by participants. To generate all the plots required for the documentation, simply run matldb_Plots_Master.m

## Verification
This folder holds numerical results (i.e., model predictions of heat transfer or material decomposition) that can be used for verification and code-to-code comparison of computational pyrolysis solvers.

Cases of interest (tentative list) include:

1. 'Pure verification' (canonical cases) a. 1D heat transfer b. Heat transfer (with generation source term) c. Internal radiation absorption d. Arhenius rate decomposition
2. ‘Code to code’ comparison (verification) (everyone has the same matl. Property sets, we each simulate the same base cases [TGA, ideal gasification, conduction…])

## Nothing is Perfect

Keep in mind that everything is subject to revision and improvement.  Mistakes can be fixed.  Commit early and often---that is the motto of open source project development.  The more eyes you have looking at your work the faster you find problems and can fix them.