# VessMorphoVis File Formats 

VessMorphoVis can read two file formats: the ASCII open source **VMV** format and the binary BBP-specific **H5** format that is based on the HDF5 library. In this page, the structure of the VMV file format will be detailed, but before we proceed, we have to remember that vascular morphologies are structured into a list of samples (or vertices), where each sample has a unique index, radius and XYZ coordinates. Each pair of vertices form a segment (or an edge). Edges are not stored explicitly in the morphology, but can be derived if needed from the edge-connectivity information. A list of edges between two branching points forms a section (or a strand). the vascular network is composed of a set of connected strands. The structure of the morphology is shown in the followinf figure. 
 
<p align="center">
  <img src="images/morphology/morphology-skeleton-structure.jpg" width=800><br \>
  <figcaption>
An illustratuon of the structure of a vascular skeleton, showing the skeleton as a list of samples, list of segments (or edegs) and list of sections (or strands). 
  </figcaption>
</p>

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

## Vertices Section 
The vertices section defines the list of all vertices in the morphology. The vertices listed in this list have unique indices, nevertheless, terminal vertices at the end of every strand or section are duplicated.

Every item in the list is composed of 5 items: These items are arranged in the following order: 
1. Vertex unique index 
2. Vertex X-coordinate 
3. Vertex Y-coordinate
4. Vertex Z-coordinate 
5. Vertex radius

The vertices section is defined between the `$VERT_LIST_BEGIN` and `$VERT_LIST_END` keywords. An example of the vertices section is as follows:

```
$VERT_LIST_BEGIN
1	95.17	-102.30	100.44	0.93
2	93.93	-99.82	99.82	0.93
3	91.76	-96.10	100.44	1.24
4	89.28	-93.00	101.06	1.24
5	87.42	-90.52	100.44	1.24
6	88.04	-88.66	101.06	1.24
7	88.04	-88.04	100.44	1.24
8	87.73	-87.42	99.82	1.55
9	89.59	-86.18	100.44	1.12
10	91.14	-85.25	99.20	0.93
11	93.00	-85.25	97.96	0.93
12	94.24	-85.56	96.72	0.62
13	90.83	-86.80	96.10	0.31
14	90.83	-88.04	95.48	0.31
15	90.83	-91.76	94.24	0.31
16	91.14	-92.07	93.00	0.31
17	96.10	-92.07	92.38	0.31
18	96.41	-92.38	90.52	0.31
19	95.48	-90.52	89.90	0.62
20	96.10	-92.38	88.66	0.62
21	96.41	-94.24	87.42	0.93
22	98.27	-94.86	86.18	0.93
$VERT_LIST_END
```
 
## Strands Section 
The strads data is stored between the `$STRANDS_LIST_BEGIN` and `$STRANDS_LIST_END`keywords. Every line in the list represented a list of connected vertices that are defined by their unique indices. The vertices section can be used as a lookup toable to construct all the strands in the morphology. 

```
$STRANDS_LIST_BEGIN
1 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 
2 38 39 40 
3 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 
4 74 75 76 
$STRANDS_LIST_END
```


## Radius Simulation Data 

Radius simulation data is reported on a per-vertex basis. Therefore, the length of the radius simulation data must be equivalent to the number of vertices in the morphology. Radius simulation data are stored between the `$RADIUS_SIMULATION_BEGIN` and `$RADIUS_SIMULATION_END` keywords. Every line in this list represents variations in radii of the vertex with respect to time. The number of simulation time steps should be corresponding to the `RADIUS_SIMULATION_TIME_STEPS` that is reported in the header section, otherwise, the radius simulation data will not be read. An example of the radius simulation section is shown below.

```
$RADIUS_SIMULATION_BEGIN
0.85 0.88 0.82 0.76 0.74 0.81 0.85 0.92 0.85 0.78 0.78 0.80 0.88 0.82 0.74 0.73 0.67 0.64 0.69 0.63 0.59 0.65 0.70 0.74 0.77 0.82 0.85 0.89 0.95 1.03 1.11 1.11 1.03 1.00 0.99 0.92 0.91 0.94 0.90 0.82 0.89 0.87 0.90 0.86 0.88 0.86 0.88 0.93 0.85 0.89 0.93 0.84 0.86 0.82 0.79 0.85 0.83 0.80 0.77 0.84 0.90 0.82 0.76 0.83 0.86 0.82 0.77 0.84 0.86 0.94 0.93 0.89 0.82 0.81 0.73 0.80 0.76 0.81 0.76 0.75 0.78 0.81 0.78 0.84 0.79 0.82 0.77 0.74 0.68 0.64 0.59 0.63 0.60 0.64 0.58 0.61 0.61 0.67 0.68 0.75 
$RADIUS_SIMULATION_END
```