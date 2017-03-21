Back to [How to guides](HowTo)

----
# How to compile and configure ANTS2 on Linux

1. Install Qt5 libraries
If your distribution has Qt5 version >= 5.2 package, you can use that one. 
If not, then go to Qt’s official [download page](http://www.qt.io/download-open-source/#section-4), click "View All Downloads" and select the offline package for your system’s arquitecture. 
Make it executable with `chmod +x` and run.

2. Install Cern Root 5 dependencies
Check this [website](http://www.qt.io/download-open-source/#section-4) for a list. 
Install the required packages mentioned there and at least the GSL package.

3. Download, compile and install Cern Root 5 (it is confirmed now that Root 6 can also be used, but some users has reported issues, different on different platforms).
Download sources from [here](http://root.cern.ch/drupal/content/downloading-root). You need to select version first. Use the recommended one.

The following instructions are for **system-wide installation**. 
Also they do not intend to be thorough. Some basic linux knowledge might be required to adapt it to your system.<br> 
If you need **user installation** check the file _README/INSTALL_ in ROOT’s source files directory. 
In that case, please make sure that when running `./configure` you pass the `--enable-gdml --enable-minuit2` parameters, similarly to the following instruction.

To compile extract the sources and inside that directory run:

```
export ROOT_PATH="/usr/local"
./configure --enable-gdml --enable-minuit2 --prefix=$ROOT_PATH
```
	
Replace `/usr/local` with the path you want root to be installed in. 
Make sure that the PATH environment variable contains $ROOT_PATH/bin.

If everything went ok, you should see this:

```
To build ROOT type:
	make
	make install
```
	
Now you need to compile, install, and make the libraries loadable so run:

```
make
sudo make install
echo $ROOT_PATH/lib/root | sudo tee /etc/ld.so.conf/root.conf
sudo ldconfig
```
	
4. Download and extract [ANTS2 source](https://github.com/andrmor/ANTS2)
5. Configure ANTS2<br>
Modify ants2.pro according to the ROOT_PATH you have chosen:

```
#---CERN ROOT---
linux-g++ || unix {
        INCLUDEPATH += $$system(root-config --incdir)
        LIBS += $$system(root-config --libs)
```

6. Build ANTS2<br>
  + Command-line mode:
    Inside ants2 directory do:

```
qmake
make
```

   + GUI mode:<br>
     In qtcreator, open Ants2 project file
     Go to menu Build -> Run qmake
     Go to menu Build -> Build all


----
Back to [How to guides](HowTo)