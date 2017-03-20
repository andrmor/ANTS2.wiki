Back to [How to guides](HowTo)

----
# How to compile and configure ANTS2 on Windows

 1. Download and install [MSVC2013 express](https://www.microsoft.com/en-us/download/details.aspx?id=44914)
 2. Download and install [Qt package](https://www.qt.io/download-open-source/#section-2)<br>
    **Important**! Select Windows 32-bit version (requires by CERN ROOT) for the MSVC compiler:<br>
    e.g., _Qt 5.8.0 for Windows 32-bit (VS 2013, 947 MB)_
 3. Download and install [CERN ROOT](http://root.cern.ch/drupal/content/downloading-root)<br>
    **Important**! Select Root 5 (Root 6 is still not available for Windows) version for "Windows Visual Studio 2013", "Release" (do NOT use debug version):<br>
    e.g., _root_v5.34.36.win32.vc12.exe_
 4. Download [ANTS2 source](https://github.com/andrmor/ANTS2).

 5. Configure ants2 project: 
    * Open ants2.pro in QtCreator (installed automatically with Qt package)
    * Check that the path to Root is correct:<br>
    `#---CERN ROOT---`<br>
    `win32 {`<br>
    `    INCLUDEPATH += c:/root/include`<br>
    `    LIBS += -Lc:/root/lib/`<br>
 6. To run ANTS2, activate “Run” in the “Build” tab of the main menu (or press Ctrl+R)

----
Back to [How to guides](HowTo)`