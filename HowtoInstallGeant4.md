Back to [How to use Geant4 in ANTS2](HowtoGeant)

----
# How to install Geant4 on Ubuntu 18.04

As the superuser, do the following steps:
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

As normal user, add the following line to .bashrc:
```
. /opt/geant4-install/bin/geant4.sh
```

----
Back to [How to use Geant4](HowtoGeant)