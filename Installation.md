## Table of Contents 

- [Prerequisites](#prerequisites)
- [Installation Procedure](#installation-procedure)
- [Sample Morphologies](#sample-morphologies)
- [Navigation](#navigation)

# Prerequisites

To run the installation script, the following tools must be installed on your system: 

+ [Git](https://git-scm.com/) 
+ [Python 3](https://www.python.org/download/releases/3.0/)

# Installation Procedure 

_VessMorphoVis_ can be installed on __Linux__ and __macOSX__ as follows:

1. Download the [setup.py](https://raw.githubusercontent.com/BlueBrain/VessMorphoVis/master/setup.py) script. 

> From the __browser__, this script can be downloaded by clicking on the link and then __Save link as...__  

<p align="center">
	<img src="images/installation/script/save-as.png" width=400>
</p>

> On __Linux__, this script can be downloaded from the terminal as follows 
>```bash
> wget https://raw.githubusercontent.com/BlueBrain/VessMorphoVis/master/setup.py
>```

> On __macOSX__, this script can be downloaded from the terminal as follows
>```bash
> curl https://raw.githubusercontent.com/BlueBrain/VessMorphoVis/master/setup.py >setup.py .
>```

2. Change access permissions of the ```setup.py``` script to be able to execute it as follows 

```bash
chmod +x setup.py 
```

3. Run the ```setup.py``` script and provide a valida or existing directory where the artifacts will be downloaded and installed. 
```bash
./setup.py --prefix=VALID_DIRECTORY  --verbose
```

Users can select the version of Blender using the ```--blender-version``` option. 

```sh
--blender-version BLENDER_VERSION
                    Blender version. 2.79, 2.80, or 2.81. By default it is 2.80.
```

4. Once done, change directory to this ```VALID_DIRECTORY``` as follows 
```bash
cd VALID_DIRECTORY/blender-bluebrain 
```

5. Run Blender from the terminal 
```bash
./blender
``` 

6. From the __Edit__ panel, open __Preferences__.
<p align="center">
	<img src="images/installation/script/preferences.png" width=600>
</p>

7. Go to the __Add-ons__ panel and load _VessMorphoVis_ from the list by checking the box: __System: VessMorphoVis__.
<p align="center">
	<img src="images/installation/script/add-ons.png" width=600>
</p>

8. Once loaded without errors, close the __Blender Pereferences__ window. 

9. If you click __N__, _VessMorphoVis_ panel will appear on the right side of Blender (in Blender 2.8). In Blender 2.79 or earlier, this panel will appear on the left side of Blender. 
<p align="center">
	<img src="images/installation/script/loading.png" width=350>
</p>


# Sample Morphologies 

To test the package, a set of sample morphology files (in VMV , SWCand H5 formats) are available upon request from the Blue Brain Project. SWC morphologies are available from the brain vasculature [(BraVA) database](http://cng.gmu.edu/brava/home.php?s=1&name_browser=false).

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

