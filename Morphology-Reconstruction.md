

# Morphology Visualization

This panel gives access to the parameters of the __Morphology Visualization Toolbox__. Note that visualization and reconstruction are used interchangebly in this context, where we draw a three-dimensional tubular skeleton from a morphology file that was originally segmented from an optical microscopy stack. The segmentation task could be implemented manually relying on a highly skilled operator or using semi-automated reconstruction methods. Unfortunately, and till now, fully automated segmentation methods are not yet available.  

# Morphology Visualization Methods 

<p align="center">
  <img src="images/morphology/vasculature-skeleton-styles-1.jpeg" width=800><br \>
  <figcaption>
  VessMorphoVis implements different algorithms for visualizing vascular networks. The outline of the morphology is sketched in (A) using thin polylines and tiny spheres to
represent the sections and samples of the morphology respectively. In (B), the morphology is illustrated by a list of points showing only the individual samples without any connectivity.
The morphology is visualized as a disconnected set of segments and sections using the same color in (C) and (F), with alternating colors in (D) and (G) and also using transparent shaders
in (E) and (H) respectively. 
  </figcaption>
</p>


The current version of _VessMorphoVis_ has support to reconstruct (or draw) vascular morphologies using there principal methods: 

+ __Sections__
+ __Segments__
+ __Samples__ 

## Drawing Morphology using Sections 
If this mode is selected, the morphology will be drawn as a set of sections, or strands, where every section is visually represented by a polyline composed of multiple vertices and interpolated with a circular cross section using a bevel object. 

<p align="center">
  <img src="images/morphology/sections.png" width=250><br\>
  <figcaption>
  Drawing the morphology as a set of individual sections, where each section is represented by a polyline.   
  </figcaption>
</p>

## Drawing Morphology using Segments
If this mode is selected, the morphology will be drawn as a set of segments, where each segment is composed of two points (or vertices). This visualization method is helping when we need to analyze and verify the structure of a section, for instance to visualize its sampling rate or overlapping segments.  

<p align="center">
  <img src="images/morphology/segments.png" width=250><br\>
  <figcaption>
  Drawing the morphology as a set of individual segments, where each segment is composed of two points or vertices.   
  </figcaption>
</p>

## Drawing Morphology using Samples 
If this mode is selected, the morphology will be drawn as a set of spheres, where each sphere represents one sample or vertex in the morphology. Note that this method is only used to visualize the distribution of the samples in the morpholgy. However, it cannot be used for large datasets. 

<p align="center">
  <img src="images/morphology/samples.png" width=250><br\>
  <figcaption>
  Drawing the morphology as a set of individual samples (or vertices), where each sample is represented by a sphere.   
  </figcaption>
</p>


# Morphology Color Coding Schemes

## Color Coding Schemes for Sections 

+ __Default (Single Color)__
+ __Alternate Coloring__ 
+ __Short Sections__
+ __Section Length__
+ __Section Surface Area__
+ __Section Volume__
+ __Number of Samples__
+ __Section Index__

### Default Coloring 

<p align="center">
  <img src="images/morphology/sections/default-coloring.png" width=250><br \>
  <figcaption>
  The default coloring scheme (Default) applied to a sample morphology. 
  </figcaption>
</p>

### Alternate Coloring  

<p align="center">
  <img src="images/morphology/sections/alternate-colors.png" width=250><br \>
  <figcaption>
  The alternating coloring scheme (Alternating Colors) applied to a sample morphology to easily visualize the different sections in the morphology. 
  </figcaption>
</p>

### Short Sections 

<p align="center">
  <img src="images/morphology/sections/short-sections.png" width=250><br \>
  <figcaption>
  The short sections coloring scheme (Short Sections) applied to a sample morphology to visualize the short sections in the morphology in a different colors to be able to easily spot them. A short sections is defined to be a section where its length is shorter than the sum of the radii of its two terminal samples.  
  </figcaption>
</p>

### Color-coding based on Section Length

<p align="center">
  <img src="images/morphology/sections/section-length.png" width=250> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;
  <img src="images/morphology/sections/section-length-color-map.png" width=275><br \>
  <figcaption>
  Color-coding the sections of a sample morphology skeleton based on the length of the sections in the morphology. Note that the colormap is drawn as a linear list of colors and the range of each element in the colormap.
  </figcaption>
</p>

### Color-coding based on Section Surface Area

<p align="center">
  <img src="images/morphology/sections/section-surface-are.png" width=250><br \>
  <figcaption>
  Color-coding the sections of a sample morphology skeleton based on the surface area of the section in the morphology.
  </figcaption>
</p>

### Color-coding based on Section Volume 

<p align="center">
  <img src="images/morphology/sections/section-volume.png" width=250><br \>
  <figcaption>
  Color-coding the sections of a sample morphology skeleton based on the volume of the section in the morphology.
  </figcaption>
</p>

### Color-coding based on Number of Samples in the Section

<p align="center">
  <img src="images/morphology/sections/section-number-samples.png" width=250> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;
  <img src="images/morphology/sections/section-number-samples-color-map.png" width=275><br \>
  <figcaption>
  Color-coding the sections of a sample morphology skeleton based on the number of samples of the sections in the morphology. Note that the colormap is drawn as a linear list of colors and the range of each element in the colormap.
  </figcaption>
</p>

### Color-coding based on Section Index

<p align="center">
  <img src="images/morphology/sections/section-index.png" width=250> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;
  <img src="images/morphology/sections/section-index-color-map.png" width=275><br \>
  <figcaption>
  Color-coding the sections of a sample morphology skeleton based on the number of indices of the sections in the morphology. Note that the colormap is drawn as a linear list of colors and the range of each element in the colormap.
  </figcaption>
</p>


## Color Coding Schemes for Segments

+ __Default (Single Color)__
+ __Alternate Coloring__ 
+ __Segment Length__
+ __Segment Surface Area__
+ __Segment Volume__
+ __Segment Index__
+ __Segment Alignment__

### Default Coloring 

<p align="center">
  <img src="images/morphology/segments/default-coloring.png" width=250><br \>
  <figcaption>
  The default coloring scheme (Default) applied to a sample morphology. 
  </figcaption>
</p>

### Alternate Coloring 

<p align="center">
  <img src="images/morphology/segments/alternate-coloring.png" width=250><br \>
  <figcaption>
  The alternating coloring scheme (Alternating Colors) applied to a sample morphology to easily visualize the different segments in the morphology.  
  </figcaption>
</p>

### Color-coding based on Segment Length 

<p align="center">
  <img src="images/morphology/segments/segment-length.png" width=250><br \>
  <figcaption>
  Color-coding the segments of a sample morphology skeleton based on the length of the segment in the morphology. 
  </figcaption>
</p>

### Color-coding based on Segment Surface Area 

<p align="center">
  <img src="images/morphology/segments/segment-surface-area.png" width=250><br \>
  <figcaption>
  Color-coding the segments of a sample morphology skeleton based on the surface area of the segment in the morphology. 
  </figcaption>
</p>

### Color-coding based on Segment Volume 

<p align="center">
  <img src="images/morphology/segments/segment-volume.png" width=250><br \>
  <figcaption>
  Color-coding the segments of a sample morphology skeleton based on the volume of the segment in the morphology. 
  </figcaption>
</p>

### Color-coding based on Segment Index

<p align="center">
  <img src="images/morphology/segments/segment-index.png" width=250> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;
  <img src="images/morphology/segments/segment-index-color-map.png" width=275><br \>
  <figcaption>
  Color-coding the segments of a sample morphology skeleton based on the number of indices of the segments in the morphology. Note that the colormap is drawn as a linear list of colors and the range of each element in the colormap.
  </figcaption>
</p>

### Color-coding based on Segment Alignment with respect to XYZ coordinates

<p align="center">
  <img src="images/morphology/segments/alignment.png" width=250> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;
  <img src="images/morphology/segments/alignment-color-map.png" width=275><br \>
  <figcaption>
  Color-coding the segments of a sample morphology skeleton based on their alignment with respect to the XYZ coordinates.
  </figcaption>
</p>


## Color Maps

The current version of __vessMorphoVis__ supports 16 different colormaps and their inverted ones including the following ones:

+ GNU Plot 
+ Gnu Plot 2 
+ Rainbow 
+ Jet 
+ Turbo
+ Magma 
+ Virvidis
+ Plasma
+ Blues
+ Reds
+ Greens 
+ Spectral 
+ Terrain 
+ Tab 10
+ Dark 2 
+ Gray Scale

These colormaps are derived from ```matplotlib```.  

<p align="center">
 <img src="images/morphology/colormaps/cm-gnu-plot.png" width=150>
 <img src="images/morphology/colormaps/cm-gnu-plot-2.png" width=150> 
 <img src="images/morphology/colormaps/cm-rainbow.png" width=150> 
 <img src="images/morphology/colormaps/cm-jet.png" width=150><br \>

<img src="images/morphology/colormaps/cm-turbo.png" width=150>
 <img src="images/morphology/colormaps/cm-magma.png" width=150> 
 <img src="images/morphology/colormaps/cm-viridis.png" width=150> 
 <img src="images/morphology/colormaps/cm-plasma.png" width=150><br \>

 <img src="images/morphology/colormaps/cm-blues.png" width=150>
 <img src="images/morphology/colormaps/cm-reds.png" width=150> 
 <img src="images/morphology/colormaps/cm-greens.png" width=150> 
 <img src="images/morphology/colormaps/cm-spectral.png" width=150><br \>

 <img src="images/morphology/colormaps/cm-terrain.png" width=150>
 <img src="images/morphology/colormaps/cm-tab-10.png" width=150> 
 <img src="images/morphology/colormaps/cm-dark-2.png" width=150> 
 <img src="images/morphology/colormaps/cm-gray-scale.png" width=150><br \>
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

