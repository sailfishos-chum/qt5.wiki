# Getting Started Guide for Devs

## Prerequisites
* SailfishOS SDK is installed and set up
* sfdk command is available in your environment

## Setting up the build engine
* Get the name of your build target  
  sfdk tools list
  It will be something like SailfishOS-4.5.0.18-aarch64 
* Add the repository to the build target  
  sfdk tools target exec SailfishOS-4.5.0.18-aarch64 ssu ar qt515 https://repo.sailfishos.org/obs/home:/rinigus:/qt515:/packaging/sailfish_latest_aarch64/   
  sfdk tools target exec SailfishOS-4.5.0.18-aarch64 ssu ur  
  sfdk tools target exec SailfishOS-4.5.0.18-aarch64 zypper ref 
   