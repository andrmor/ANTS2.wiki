Back to [Installation guides](Ants2Install)

----
# How to compile and configure ANTS2 on Windows

 1. Download and install MSVC2013 32bit (it is the latest version supported by CERN ROOT).
    "Express" and "Community" versions are free.<br>
    [Online installer](http://coimbra.lip.pt/ants/bin/en_visual_studio_express_2013_for_windows_desktop_with_update_4_x86_web_installer_5920577.exe) can be downloaded from the ANTS2 page.
 2. Download and install [Qt package](https://www.qt.io/download-open-source/#section-2)<br>
    **Important**! Select Windows 32-bit version (required by CERN ROOT) for the MSVC compiler:<br>
    e.g., _Qt 5.8.0 for Windows 32-bit (VC 2013, 947 MB)_<br>
    _New!_ Recently, Qt page was changed, now a common online installer is provided for all versions (e.g. "Qt 5.9.0 for Windows (2.3 GB)"). Download and run it; when asked, selected only the latest version of Qt which supports MSVC2013 32bit (e.g. 5.8): for this version check only two checkboxes: "msvc2013 32-bit" and "Qt Script".
 3. Download and install [CERN ROOT](https://root.cern.ch/releases)<br>
    **Important**! Select Root 5 (Root 6 is still not available for Windows) latest version (warning: disreguard 5.99 versions - typo in the version number).<br>
    Select version for Windows, Visual Studio 2013 option, "Release" (do NOT use debug version):<br>
    e.g., _root_v5.34.36.win32.vc12.exe_<br>
    We recommend to install root in C:\root - in this case you do not need to change the path to root in ants2.pro project file.
    **Important**! Add ROOT to system path when asked by the installer! If installer complains, check that C:\root\bin has been added to the system path.
 4. Download [ANTS2 source](https://github.com/andrmor/ANTS2). Use "master" branch for a stable version, or "Dev" branch for more recent but potentially less stable version.

 5. Configure ants2 project: 
    Open ants2.pro in QtCreator (installed automatically with Qt package) and check that the path to Root is correct (note: Qt uses unix slashes in the path):
```
    #---CERN ROOT---
    win32 {
        INCLUDEPATH += c:/root/include
        LIBS += -Lc:/root/lib/
```
In the beginning of the anst2.pro file there is a selector to enable optional features:
```
#--------------ANTS2--------------
ANTS2_MAJOR = 4
ANTS2_MINOR = 5

#Optional libraries
#CONFIG += ants2_cuda        #enable CUDA support - need NVIDIA GPU and drivers
#CONFIG += ants2_flann       #enable FLANN (fast neighbour search) library
#CONFIG += ants2_fann        #enables FANN (fast neural network) library
#CONFIG += ants2_eigen3      #use Eigen3 library instead of ROOT for linear algebra
#CONFIG += ants2_RootServer  #enable cern CERN ROOT html server
```
 If you have not installed any of the optional packages, check that all these CONFIG lines are commented (start with "#"). For the guide on how to install these optional features, see [this page](OptionalFeatures).

 If you have downloaded Dev branch, check that optimization is on (ant2.pro line number ~600):
```
#---Optimization of compilation---
win32 {
  #uncomment the next two lines to disable optimization during compilation. It will drastically shorten
  #compilation time, but there are performance losses, especially strong for LRF computation
  #QMAKE_CXXFLAGS_RELEASE -= -O2
  #QMAKE_CXXFLAGS_RELEASE *= -Od
}
```
make sure that these two lines starting with QMAKE are commented away (start with "#" symbol).

 6. To run ANTS2, click “Run” in the “Build” tab of the main menu (or press Ctrl+R)

 If ANTS2 crash on start, check that the system path contains path to ROOT bin folder:<br> e.g., "c:\root\bin;" if c:\root was used as the path.

 If you would like to run ants2.exe standalone (not from QtCreator), follow the following [guide](HowtorunStandalone).

----
Back to [Installation guides](Ants2Install)