Back to [How to compile and configure ANTS2 on Windows](HowtoonWindows)

----
# How to run ants2.exe standalone

  1. Find **Qt bin** directory, e.g., <br>
     C:\Qt\Qt5.8.0\5.8\msvc2013\bin
  2. Find **ANTS2 release** directory, e.g. <br>
     D:\QtProjects\ANTS2git\ANTS2\build-ants2-Desktop_Qt_5_8_0_MSVC2013_32bit-Release\release
  3. From **Qt bin** to **ANTS2 release** copy the following drivers:

     QtCore.dll<br>
     Qt5Gui.dll<br>
     Qt5Networks.dll<br>
     Qt5Script.dll<br>
     Qt5WebSockets.dll<br>
     Qt5Widgets.dll<br>
     Qt5WinExtra.dll<br>

  4. Find **Qt plugin** directory, e.g., <br>
     C:\Qt\Qt5.8.0\5.8\msvc2013\plugins
  5. From **Qt plugin** directory copy "platforms" directory to **ANTS2 release**.

  6. If you Qt version < 5.8, you might also need to copy from **Qt bin** the following drivers, if present:

     icudt53.dll<br>
     icuin53.dll<br>
     icuuc53.dll<br>  

----
Back to [How to compile and configure ANTS2 on Windows](HowtoonWindows)