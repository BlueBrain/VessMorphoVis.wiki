
## Table of Contents 

- [Morphology Analysis](#morphology-analysis)
  * [User Interface](#user-interface)
  * [Opening the Morphology Analysis Panel](#opening-the-morphology-analysis-panel)
  * [Exporting Analysis Results](#exporting-analysis-results)
  * [Creating Analysis Plot](#creating-analysis-plot)
  * [Configuration File](#configuration-file)
- [Navigation](#navigation)

# Morphology Analysis 

## User Interface 
<p align="center">
  <img src="images/panels/morphology_analysis.jpeg" width=800>
</p>


## Opening the Morphology Analysis Panel

Once a new morphology is loaded, the analysis module is invoked and all the analysis kernels are performed. The analysis results are stored into a simplified structure that is mapped to show a fact sheet (per arbor) in the GUI of Blender.

<p align="center">
	<img src="images/panels/morphology_analysis.jpeg" width=400>
</p>

When you toggle (or click on) the __Morphology Analysis__ tab highlighted above, the following panel, or a similar one depending on the version of _NeuroMorphoVis_, will appear showing all the analysis results of the morphology.

<p align="center">
  <img src="images/panels/morphology_analysis_panel.jpeg" width=400>
</p>

By default, the analysis results of the entire morphology is selected. 

<p align="center">
	<img src="images/modules/analysis/analysis-2.png" width=400>
</p>

Users can also display the analysis fact sheet per arbor by clicking on the checkbox of a specific arbor, for example the Apical Dendrite.

<p align="center">
	<img src="images/modules/analysis/analysis-4.png" width=400>
</p>

Similarly, the fact sheet of the Axon can be displayed by clicking on the Axon checkbox. 

<p align="center">
	<img src="images/modules/analysis/analysis-5.png" width=400>
</p>

## Exporting Analysis Results 
Users can export the analysis results into a text file that can be easily parsed by Python for user-specific tasks. An example is demonstrated below. Note that the results are reported for the whole morphology skeleton and on a per-arbor-basis as well. 