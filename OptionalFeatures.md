Back to [Installation guides](Ants2Install)

----
# How to configure optional features of ANTS2

## Neutron cross-section data
  + Create a directory and unzip there files from the NeutronCrossSections.zip file (root of the ANTS2 source)
  + In GUI, open **Material inspector window** and click on **Options** button (bottom-right corner)
  + In _Path to cross-section files_ indicate the directory you created
  + Check _Automatically look for neutron cross-section files_
  + In _Elastic scattering file name structure_ three text fields put, respectively:
    + "elastic", "", and ".txt"     (without quotation symbols!)  
  + In _Absorption file name structure_ three fields fields put:
    + "non", "", ".txt"     (without quotation symbols!)
  + Check that the cross-section unit selector is set to "eV-barns"

  Note: all cross-section files in this collection of files were generated using this [online tool](https://www-nds.iaea.org/exfor/endf.htm) provided by IAEA nuclear darta services. Each extracted cross-section file has a header with the reaction/database information.

## Event reconstruction using graphics card
  If your computer is equipped with an Nvidia GPU card (must be CUDA-capable), it is possible to configure ANTS2 to run statistical event reconstruction on GPU:
 + Download and install the [CUDA toolkit](https://developer.nvidia.com/cuda-downloads).<br>
   **Important on Windows**! Avoid spaces in the installation directory name (use, e.g., "c:\cuda\toolkit")
 + Enable CUDA in ANTS2.<br> 
   Look for the following line in the top of ants2.pro and remove the '#' sign in the beginning of the line:<br>

```
   CONFIG += ants2_cuda        #enable CUDA support
```

 + On Windows, configure the path to the toolkit in ants.pro:<br>
   
```
#---CUDA---
ants2_cuda {
    #Path to CUDA toolkit:
    win32 { CUDA_DIR = "C:/cuda/toolkit" }
    linux-g++ || unix { CUDA_DIR = $$system(which nvcc | sed 's,/bin/nvcc$,,') }
```

 + Rebuild ANTS2:<br>
   Do _Clean All_, then _Run qmake_ and _Build All_ from the **Build** menu of the QtCreator.

## Eigen3 library for fast LRF fitting
 + Download [Eigen3](http://eigen.tuxfamily.org/index.php?title=Main_Page) library. It is a header library, no compilation is needed.
 + Enable Eigen3 in ANTS2. Look for the following line in the top of ants2.pro and remove the '#' sign in the beginning of the line:

```
CONFIG += ants2_eigen3
```

 + Configure the path in ants.pro:

```
#---EIGEN---
     win32 { INCLUDEPATH += C:/eigen3 }
     linux-g++ || unix { INCLUDEPATH += /usr/include/eigen3 } 
```

 + Rebuild ANTS2:<br>
   Do _Clean All_, then _Run qmake_ and _Build All_ from the **Build** menu of the QtCreator.

## Event reconstruction/filtering using kNN algorithm
+ Download [FLANN](http://www.cs.ubc.ca/research/flann/) library.
+ Enable FLANN in ANTS2. Look for the following line in the top of ants2.pro and remove the '#' sign in the beginning of the line:

```
CONFIG += ants2_flann        #enables FLANN
```

 + Configure the path in ants.pro:

```
#---FLANN---
ants2_flann {
     win32 {
        LIBS += -LC:/FLANN/lib -lflann
        INCLUDEPATH += C:/FLANN/include
```

+ Rebuild ANTS2:<br>
   Do _Clean All_, then _Run qmake_ and _Build All_ from the **Build** menu of the QtCreator.

## Event reconstruction using artificial neural networks
+ Download and install [FANN](http://leenissen.dk/fann/html/files2/installation-txt.html) library.
+ Enable FANN in ANTS2. Look for the following line in the top of ants2.pro and remove the '#' sign in the beginning of the line:

```
CONFIG += ants2_fann        #enables FANN
```

+ Configure the path in ants.pro:

```
#---FANN---
ants2_fann {
    win32 {
        LIBS += -Lc:/FANN-2.2.0-Source/bin/ -lfannfloat
        INCLUDEPATH += c:/FANN-2.2.0-Source/src/include
        DEFINES += NOMINMAX
     }
     linux-g++ || unix { LIBS += -lfann }
```

+ Rebuild ANTS2:<br>
   Do _Clean All_, then _Run qmake_ and _Build All_ from the **Build** menu of the QtCreator.


----
Back to [Installation guides](Ants2Install)