Back to [How to guides](HowTo)

----
# How to compile and configure ANTS2 on Linux

## Install Qt5 libraries
If your distribution has Qt5 version >= 5.2 package, you can use that one. 
If not, then go to Qt’s official [download page](http://www.qt.io/download-open-source/#section-4), click "View All Downloads" and select the offline package for your system’s arquitecture. 
Make it executable with `chmod +x` and run.

## Install Cern Root 5 dependencies
Check this [website](http://www.qt.io/download-open-source/#section-4) for a list. 
Install the required packages mentioned there and at least the GSL package.

## Download, compile and install Cern Root
We recommended to use Root 5. It was already confirmed that Root 6 can also be used, however, some users has reported platform-dependent issues.<br>
Download source from [here](http://root.cern.ch/drupal/content/downloading-root). You need to select version first. Use the recommended one.

The following instructions are for **system-wide installation**.<br>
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
	
## Install ANTS2
Download and extract [ANTS2 source](https://github.com/andrmor/ANTS2)<br>
Configure ANTS2 by modifying ants2.pro file according to the ROOT_PATH you have chosen:

```
#---CERN ROOT---
linux-g++ || unix {
        INCLUDEPATH += $$system(root-config --incdir)
        LIBS += $$system(root-config --libs)
```

Now build ANTS2<br>
  + Command-line mode<br>
    Inside ants2 directory do: `qmake`  and then `make`
  + GUI mode<br>
    In qtcreator, open Ants2 project file<br>
     Go to menu Build -> Run qmake<br>
     Go to menu Build -> Build all<br>


----
Back to [How to guides](HowTo)