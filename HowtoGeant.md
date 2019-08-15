Back to [How-to guides](Howto)

----
# How to use Geant4 in ANTS2

## Requirements
1. Install Geant4 (v 10.5+ recommended)<br>
For example, on Ubuntu 18.04 you can do it following [these instructions](HowtoInstallGeant4)
```
export VERSION=10.5.1
wget https://github.com/Geant4/geant4/archive/v$VERSION.tar.gz
tar -xzf v$VERSION.tar.gz -C /opt
rm v$VERSION.tar.gz
mkdir /geant4-build
cd /geant4-build
cmake -DCMAKE_INSTALL_PREFIX=/opt/geant4-install -DGEANT4_USE_GDML=ON -DCMAKE_BUILD_TYPE=Release -DGEANT4_INSTALL_DATA=ON -DGEANT4_USE_OPENGL_X11=ON -DGEANT4_USE_XM=ON -DGEANT4_USE_QT=ON -DGEANT4_BUILD_MULTITHREADED=OFF /opt/geant4-$VERSION && make -j3 
make install
```
2. Install G4ants: see https://github.com/andrmor/G4ants
3. Configure the paths in General_Settings/Geant4:
    * Exchange directory: there files for Geant4 <-> Ants2 exchange will be created
    * Indicate G4ants executable 
4. 


----
Back to [How-to guides](Howto)