## Getting started with Qt 5.15 for developers

### Prerequisites
* SailfishOS SDK is installed and set up
* `sfdk` command is available in your environment
* Read ["Building packages - advanced techniques/" on docs.sailfishos.org](https://docs.sailfishos.org/Develop/Apps/Tutorials/Building_packages_-_advanced_techniques/)

### Setting up the build engine
* Get the name of your build target  
  It will be something like `SailfishOS-4.5.0.18-aarch64`
```
sfdk tools list
```  
* Add the repository to the build target
```
sfdk tools target exec SailfishOS-4.5.0.18-aarch64 ssu ar chum https://repo.sailfishos.org/obs/sailfishos:/chum/4.5.0.19_aarch64
sfdk tools target exec SailfishOS-4.5.0.18-aarch64 ssu ur  
sfdk tools target exec SailfishOS-4.5.0.18-aarch64 zypper ref 
```
### Build the project
* Clone our example project  
  This example contains pre-configured `.spec` and `.pro` (Qt project) files to let you start quickly.
```
git clone https://github.com/sailfishos-chum/sample-sfos-qqc2
cd sample-sfos-qqc2
```
* Set the default target  
```
sfdk config target=SailfishOS-4.5.0.18-aarch64
```
* Build the project  
```
sfdk build
```
* Deploy the project  
```
sfdk deploy --sdk
```
* Run the example application on a SailfishOS device