# CKeyword Wiki
## Table of Contents
1. Table of Contents
1. Modules
    * Monitor
    * BufferedIOManager
    * TaskAssembler
    * Dispatcher
    * Runner 
    * MathModule

## Modules
* Monitor
* BufferedIOManager
* TaskAssembler
* Dispatcher
* Runner
* MathModule

#### Monitor
This module is the one running on top of everything else. It communicates with the other modules to start/stop them while talking to the user and giving it useful information.

#### BufferedIOManager
This module will keep a supply of text corpus to be analyzed by the runners in a buffer while taking care of the keywords extracted by the runners also in a buffer. The buffers will prevent the runners from accessing the same memory location and causing incoherence in the data. The module will create and manage two buffers used in the following manner.
![IOManager buffer diagram](https://github.com/ChowderII/CKeyword/blob/master/media/BufferedIOManagerDiagram.png)

### Dispatcher
The Dispatcher is the module who will manage the runners. It will make sure the threads are operating at full count capacity and that whenever a thread ends, another is created as soon as possible as long as there are items in the output list from the IOManager.

### Runner
Runner is the thread module. Being managed by the Dispatcher, runners are created to calculate the proper keyword for a given corpus. As soon as they are done, they place their work in the input stream of the IOManager and terminate themselves. 

### MathModule
This is the module that will contain all the formulas required for the runners to perform their calculations. Formulas are separated in two categories *TF* for Term Frequency and *IDF* for Inverse Document Frequency:
#### TF
##### Boolean weight 
![Boolean weight formula](https://github.com/ChowderII/CKeyword/blob/master/media/IDBoolean.gif)
##### Raw Count 
![Raw count formula](https://github.com/ChowderII/CKeyword/blob/master/media/IDRawCount.gif)
##### Term Frequency 
![Term frequency weight formula](https://github.com/ChowderII/CKeyword/blob/master/media/IDTermFrequency.gif)
##### Augmented Frequency weight 
![Augmented frequency weight formula](https://github.com/ChowderII/CKeyword/blob/master/media/IDAugmentedFrequency.gif)

### IDF
##### Augmented Frequency weight 
![Unary inverted weight](https://github.com/ChowderII/CKeyword/blob/master/media/IDFUnary.gif)
