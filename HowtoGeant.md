Back to [How-to guides](Howto)

----
# How to use Geant4 in ANTS2

## Requirements
1. Install Geant4 (v 10.5+ recommended)<br>
For example, on Ubuntu 18.04 you can do it following [these instructions](HowtoInstallGeant4)
2. Install G4ants: see https://github.com/andrmor/G4ants

## In ANTS2:
On Mainwindow -> "Simulation" tab -> "Particle + photons" tab press "Show / hide advanced options" button.
1. Configure the paths (Press "Parthes" button):
    * Set exchange directory: there files for Geant4 <-> Ants2 exchange will be created
    * Indicate G4ants executable (e.g. /home/username/G4ants/g4ants)
2. Check "Track particles in Geant4":  it will activate delegation of particle tracking to Geant4 in simulations
3. Configure "Options":
    * Select the physics list
    * Modify / add additional Geant4 command which will be activated before Geant4 simulation will start
    * Select sensitive volumes: energy deposition in these volumes will be collected and send back to ANTS2 for generation of optical photons. Volume names as well as wildcards (E.g. Scint* will add to sensitive volumes all volumes with names starting with Scint). Multiple volumes can be added (use one volume/wildcard per line).
    



----
Back to [How-to guides](Howto)