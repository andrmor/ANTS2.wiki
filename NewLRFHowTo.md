Back to [How-to guides](HowTo)

----
# Quick guide
An LRF is essentially a form of detector response model. In order to create them you need to have a [[geometrical model|GeometryWindow]] (at least the correct sensor positions), and events (either [[simulated|MainWindow]] or [[reconstructed|ReconstructionW-ndow]]. The ideal number of events depends on a number of factors, such as the type of LRFs, number of sensors, quality of data, etc, but about 5000 flood simulated events is usually a good initial guess.

Now we need to inform ANTS2 on how to reconstruct the LRFs. As a simple case, let us consider that we have enough simulated events, and the detector has an axial symmetry so we want to end up with _Axial_ LRFs. We need to add an **Instruction** and **Make LRFs**:
 * If you are using GUI:
   * Press the **Add instruction** button, and by default it should be as desired:
     * Instruction type (the combobox next to the name of the instruction) is _Fit a layer of LRFs_
     * **Lrf Category** is set to _Bspline_
     * **Lrf Type** is set to _Axial_
     * **Nodes** are set to 10
   * After confirming that the instruction is as desired, press the **Make Lrfs** button
 * If you are using [[script mode|ScriptMode]], you can copy-paste the following script, and run it:

       var instructions = [
       { type : "Fit Layer",
         data : {
             Lrf : {
                 Category : "Bspline", Type : "Axial",
                 Settings : {"flat top" : true, nint : 10 }
             }
         }
       }
       ]
       newLrf.Make("Recipe's name", instructions, true, true, true)

Now you should have a set of LRFs. You can confirm it by observing that the **History** (the middle treewidget) has a new entry, with a sub-entry (these are explained in [Basic concepts](#basic-concepts)). For script you can check if the return value is an empty string. It is possible to fit to multiple (different) types of LRFs, choose the sensors that get fit, and more. See [Instruction types](#instruction-types) for that.

Now you can use the newly created LRFs. Just make sure you selected the new module in the **LRFs tab** in the [[Reconstruction Window|ReconstructionW-ndow]]! But before that, you can check if you have sane LRFs by activating the **Add data** checkbox and pressing the **Plot Radial** button. This shows a plot of the resulting LRF for the selected sensor number on top of a histogram of the data used for fitting, which gives a chance to analyze what went wrong:
 * if the fit can't change quickly enough to keep up with the data, you should increase the number of nodes
 * if the fit is too jagged, you should decrease the number of nodes or increase the number of events
 * if the fit is too jagged but only towards the end of the range, you can try to mess with the compression settings (see the [[Bspline LRFs|BsplineLRFs]] for that)

## Basic concepts
By now you may be wondering what exactly is an **Instruction**, or the **History**, and how they work together. Let us then go through the major concepts of this module:
 * A **Sensor** is a sum of **Layers** associated with a particular photosensor from the geometry.
 * A **Layer** is simply an LRF and a coefficient.
 * A **Recipe** is a set of Instructions used to create the LRFs. With input data (e.g. events) it produces a group of Sensors, a so-called Version. If you are familiar with the [[old LRF module|OldLrfHowto]], a Recipe of a single Instruction of _Fit a Layer of LRFs_ is similar to the Make LRF Settings.
 * An **Instruction** describes how input data is to be interpreted (e.g. fit LRFs) in order to create/manipulate a Sensor group.
 * A Recipe **Version** is a group of Sensors resulting from applying a Recipe on some input data. If you are familiar with the [[old LRF module|OldLrfHowto]] a Version is similar to an Iteration.
 * The **History** contains all **Recipes** and their respective **Versions**. You can use the [History tree](NewLrfWindow#history-tree) to explore these.

# Instruction types
## Fit layer of LRFs
This instruction uses the event signals and positions of each sensor to fit an LRF, which is then assigned as a new layer to a Sensor. The LRF creation settings dictate how the LRF is fit, and are dependent on the Category and Type of LRF. The resulting layers' gains are always 1.0 except in the case of groupping, where the LRF's coefficient is the strength of an LRF relative to the LRFs of the other Sensors.

This instruction's settings have the following effects:
 * **Sensor group**: Works only with the sensors from the selected reconstruction group.
 * **Composition**: Allows to further limit the selection of the above group.
 * **Stack operation** dictates how the generated layers will stack with the ones generated from previous instructions:
   * **Append to group**: The Layer will be appended to the Sensor.
   * **Overwrite group**: The Sensor will consist only of the new layer.
 * **Groupping**: If some kind of symmetry is assumed on the detector, it is possible to improve statistics by selecting the proper groupping. THe following symmetries are supported:
   * One for all
   * By distance to center of detector
   * Assume square packing
   * Assume hexagonal packing 
 * **Lrf Category** and **Lrf Type**: This is the determining factor of how LRFs are to be fit. See [LRF Types](#lrf-types) for a better description.
 * The remaining settings that show in this instruction are regarding the chosen Lrf Type.

## Inherit a set of sensors
Uses a duplicate of the Sensors of another Recipe. With **Sensor selection** it is possible to filter the desired Sensors.

# LRF Types
## Bspline Category
ANTS2 can use Cardinal [[Bsplines|https://en.wikipedia.org/wiki/B-spline]] of the 3rd degree as LRFs.
### Axial(3D)
### (Sliced)XY
## Script Category
### Polar(+Z)
### Cartesian(+Z)
## Plugins
