# VessMorphoVis File Formats 

VessMorphoVis can read two file formats: the open source **VMV** format and the BBP-specific **H5** format that is based on the HDF5 library. In this page, the structure of the VMV file format will be detailed.  

# VMV File Format 
The VMV format is an ASCII file format that can encode structural and functional data in a very simple manner. Morphology structure is defined by a list of samples or vertices, and the edge connectivity is defined by a list of edges or segments. The strand connectivity is optional. 


## File Header 
The VMV file header contains information about the file content. The header section is defined between $PARAM_BEGIN and $PARAM_END keywords that are normally existing at the beginning of the file. The header section contains a summary of the file, for example the total number of vertices and strands in the morphology. It also contains information concerning the simulation data, for example the number of simulation steps for a specific type of simulation. 

An example header section is as follows:

```
$PARAM_BEGIN
NUM_VERTS	                3514
NUM_STRANDS	                109
RADIUS_SIMULATION_TIME_STEPS	100
FLOW_SIMULATION_TIME_STEPS      200
PRESSURE_SIMULATION_TIME_STEPS  300
$PARAM_END
```

## Vertice Section 
The vertices section defines the list of all vertices in the morphology. The vertices listed in this list have unique IDs, nevertheless, terminal vertices at the end of every strand or section are duplicated.   
 