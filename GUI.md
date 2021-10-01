## Table of Contents 

- [Rationale](#rationale)
- [Landing](#landing)
- [Using the Toolboxes](#using-the-toolboxes)
  * [Input / Output](#input---output)
  * [Morphology Analysis](#morphology-analysis)
  * [Morphology Reconstruction](#morphology-reconstruction)
  * [Mesh Reconstruction](#mesh-reconstruction)
  * [About](#about)
- [Navigation](#navigation)

# Rationale 
To make it accessible to scientists with minimal programming knowledge or even with no programming experience at all, the core functionality of _VessMorphoVis_ is exposed to users via friendly graphical user interface to allow them to navigate and adjust the parameters of the different toolboxes. This page provides a detailed guide to use _VessMorphoVis_ from the GUI of Blender. 

# Landing 
After loading it from the [Add-ons](https://docs.blender.org/manual/fi/dev/editors/preferences/addons.html?highlight=addons) manager of Blender, _VessMorphoVis_ should appear as a new tab on the left side of Blender 2.7X and on the right side in Blender 2.8X. In Blender 2.8X, you can show/hide this tab by clicking on the __N__ key.

<p align="center">
	<img src="images/panels/loading-nmv-with-n-key-low.jpeg" width="800">
</p>

When the user clicks on this tab, the following panels will appear.

<p align="center">
	<img src="images/panels/input_output_panel.jpeg" width="350">
</p> 

In the current version of _VessMorphoVis_, this panel contains seven sections:

+ __Input / Output__ 
+ __Morphology Analysis__
+ __Morphology Toolbox__
+ __Mesh Toolbox__ 
+ __About__

By default, the _Input / Output_ panel is open while the rest of the panel are closed. This action is intended to avoid any distraction or negative impressions given to the user. Each panel has already several parameters that can be configured to control certain aspects. Therefore, it is advisable to open __only__ the panel the user is interested in and close the rest of the panels to avoid any distraction.

Before switching to any other panel, users must specify in the _Input / Output_ panel the __input morphology__ and the __output directories__ where the different artifacts will be generated. This [guide](https://github.com/BlueBrain/VessMorphoVis/wiki/Input-&-Output) explains how to use the _Input / Output_ panel to select a specific vascular morphology.

# Using the Toolboxes      
After selecting the input morphology as shown in the previous section, the users can navigate to any of the toolboxes by clicking on their respective panels to process the morphology according to their specific purposes. It is highly recommended to close the _Input / Output_ panel before moving to the other panels. 

## Input / Output 

<p align="center">
	<img src="images/panels/input_output.jpeg" width="800">
</p> 

<p align="center">
	<img src="images/panels/input_output_panel.jpeg" width="350">
</p> 

## Morphology Analysis 

The _Morphology Analysis_ toolbox can be loaded by clicking on the _Morphology Analysis_ tab. This [guide](https://github.com/BlueBrain/VessMorphoVis/wiki/Morphology-Analysis) explains how to use this toolbox to analyze the morphology skeleton.      

<p align="center">
	<img src="images/panels/morphology_analysis.jpeg" width="800">
</p> 

<p align="center">
	<img src="images/panels/morphology_analysis_panel.jpeg" width="350">
</p> 

## Morphology Reconstruction 

The _Morphology Reconstruction_ toolbox can be loaded by clicking on the _Morphology Toolbox_ tab. This [guide](https://github.com/BlueBrain/VessMorphoVis/wiki/Morphology-Reconstruction) explains how to use this toolbox to create and sketch three-dimensional models of the morphology.

<p align="center">
	<img src="images/panels/morphology_reconstruction.jpeg" width="800">
</p> 

<p align="center">
	<img src="images/panels/morphology_reconstruction_panel.jpeg" width="350">
</p> 

## Mesh Reconstruction  

The _Mesh Reconstruction_ toolbox can be loaded by clicking on the _Mesh Toolbox_ tab. This [guide](https://github.com/BlueBrain/VessMorphoVis/wiki/Mesh-Reconstruction) explains how to use this toolbox to create polygonal mesh models of the vascular skeleton.

<p align="center">
	<img src="images/panels/mesh_reconstruction.jpeg" width="800">
</p> 

<p align="center">
	<img src="images/panels/mesh_reconstruction_panel.jpeg" width="350">
</p> 

## About 
If you would like to update _VessMorphoVis_, you can open this tab and clock on the __Update__ button, which will pull the latest version of the tool and restarts your Blender application. Note that [Git](https://git-scm.com/) must be installed on the system to successfully pull the latest release from the repository.  

<p align="center">
	<img src="images/panels/about.jpeg" width="800">
</p> 

<p align="center">
	<img src="images/panels/about_panel.jpeg" width="350">
</p> 

--- 

# Navigation 

+ Starting 
  + [Home](https://github.com/BlueBrain/VessMorphoVis/wiki)
  + [Downlading VessMorphoVis](https://github.com/BlueBrain/VessMorphoVis/wiki#downloading-package)
  + [Installing VessMorphoVis](https://github.com/BlueBrain/VessMorphoVis/wiki/Installation)
  + [Running VessMorphoVis](https://github.com/BlueBrain/VessMorphoVis/wiki/Running-VessMorphoVis)
  + [FAQs](https://github.com/BlueBrain/VessMorphoVis/wiki/FAQs)

+ Panels 

  + [Input / Output](https://github.com/BlueBrain/VessMorphoVis/wiki/Input-&-Output)
  + [Morphology Analysis](https://github.com/BlueBrain/VessMorphoVis/wiki/Morphology-Analysis)
  + [Morphology Reconstruction](https://github.com/BlueBrain/VessMorphoVis/wiki/Morphology-Reconstruction)
  + [Mesh Reconstruction](https://github.com/BlueBrain/VessMorphoVis/wiki/Mesh-Reconstruction)
  + [About VessMorphoVis](https://github.com/BlueBrain/VessMorphoVis/wiki/About)

+ Other Links 

  + [Analysis Kernels](https://github.com/BlueBrain/VessMorphoVis/wiki/Analysis)
  + [Configuration File](https://github.com/BlueBrain/VessMorphoVis/wiki/Configuration-File)

--- 

<p align="center">
  <img src="images/logos/vmv-logo.png" width=500>
</p>

<p align="center">
  <img src="images/logos/epfl-logo.png" width=150>
</p>

