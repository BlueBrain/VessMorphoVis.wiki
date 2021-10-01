

# Morphology Visualization

This panel gives access to the parameters of the __Morphology Visualization Toolbox__. Note that visualization and reconstruction are used interchangebly in this context, where we draw a three-dimensional tubular skeleton from a morphology file that was originally segmented from an optical microscopy stack. The segmentation task could be implemented manually relying on a highly skilled operator or using semi-automated reconstruction methods. Unfortunately, and till now, fully automated segmentation methods are not yet available.  

# Morphology Reconstruction Method 

_VessMorphoVis_ has support to reconstruct (or draw) neuronal morphologies using various methods including: 

+ __Disconnected Sections__
+ __Disconnected Segments__ 
+ __Connected Sections__ 
+ __Progressive__ 
+ __Samples__ 

<p align="center">
  <img src="images/morphology/vasculature-skeleton-styles-1.jpeg" width=800><br \>
  <figcaption>
  VessMorphoVis implements different algorithms for visualizing vascular networks. The outline of the morphology is sketched in (A) using thin polylines and tiny spheres to
represent the sections and samples of the morphology respectively. In (B), the morphology is illustrated by a list of points showing only the individual samples without any connectivity.
The morphology is visualized as a disconnected set of segments and sections using the same color in (C) and (F), with alternating colors in (D) and (G) and also using transparent shaders
in (E) and (H) respectively. 
  </figcaption>
</p>