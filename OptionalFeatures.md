Back to [How to](HowTo)

----
# How to configure optional features of ANTS2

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


•Rebuild ANTS2:
 Clean_All/ Run_qmake/ Build_All from the “Build” menu of QtCreator


----
Back to [How to](HowTo)