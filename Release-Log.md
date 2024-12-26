1.0.2   Minor Upgrade Release
* Add support for running as a Linux service

1.0.1   Minor Upgrade Release 
* Reverts to Keras V2 files produced by TeachableMachine to simplify model production
* Adds Allskycam sampling so every nth image is stored in a folder to facilitate training images
* Logging issues resolved

1.0.0   Milestone release
* Object oriented code
* training of new models to remove version dependency in Tensorflow/Keras using TeachingMachine to generate model
* Labels file not required
* Parameters now stored in INI file
* mlCloudDetect.log includes detailed logging
* Simplified output:
    * Cloud History removed
    * Cloud.txt file removed
    * Allskycam.txt file removed
    * End user configurable output formerly roofStatus.txt
* Windows requirements harmonized with Python

0.9.0   Initial release 
* Parameters to enable use in Windows
* Creates files with roofStatus.txt for whether the roof should be open or not
* allskycam.txt for text to include in allskycam displays
* cloudHistory.txt for cloud history
