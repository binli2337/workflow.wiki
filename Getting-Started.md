This page will show you how to run regression test cases using ufs-s2s-model on Hera (NOAA's R&D HPCS) or WCOSS Phase 2. If you have any problems, please check the issues pages.

  1. [Downloading the source code](#downloading-the-source-code)
  1. [Compiling the models](#compiling-the-models)
  1. [Running test cases](#running-test-cases)
 
## Downloading the source code
```
% git clone https://github.com/ufs-community/ufs-s2s-model
% cd ufs-s2s-model
% git checkout develop (or tags)
% git submodule update --init --recursive
```
## Compiling the models
```
% ./NEMS/NEMSAppBuilder app=coupledFV3_MOM6_CICE 
```
## Running test cases
```
% ./NEMS/NEMSCompsetRun -f
```


 
  
