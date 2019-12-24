 1. [FV3 restart files](#turning-on-debug-in-compilation)
  1. [Turning off ESMF PET logs](#turning-off-esmf-pet-logs)
  1. [Using ESMF in debug mode](#using-ESMF-in-debug-mode)
 
## FV3 restart files
For cold start runs, the restart files are:
```
sfc_data.tile1.nc
sfc_data.tile2.nc
sfc_data.tile3.nc
sfc_data.tile4.nc
sfc_data.tile5.nc
sfc_data.tile6.nc
gfs_data.tile1.nc
gfs_data.tile2.nc
gfs_data.tile3.nc
gfs_data.tile4.nc
gfs_data.tile5.nc
gfs_data.tile6.nc
```
For warm start runs, the restart files are:
```
coupler.res
fv_core.res.nc
fv_core.res.tile1.nc
fv_core.res.tile2.nc
fv_core.res.tile3.nc
fv_core.res.tile4.nc
fv_core.res.tile5.nc
fv_core.res.tile6.nc
fv_srf_wnd.res.tile1.nc
fv_srf_wnd.res.tile2.nc
fv_srf_wnd.res.tile3.nc
fv_srf_wnd.res.tile4.nc
fv_srf_wnd.res.tile5.nc
fv_srf_wnd.res.tile6.nc
fv_tracer.res.tile1.nc
fv_tracer.res.tile2.nc
fv_tracer.res.tile3.nc
fv_tracer.res.tile4.nc
fv_tracer.res.tile5.nc
fv_tracer.res.tile6.nc
phy_data.tile1.nc
phy_data.tile2.nc
phy_data.tile3.nc
phy_data.tile4.nc
phy_data.tile5.nc
phy_data.tile6.nc
sfc_data.tile1.nc
sfc_data.tile2.nc
sfc_data.tile3.nc
sfc_data.tile4.nc
sfc_data.tile5.nc
sfc_data.tile6.nc
```
For NEMS and FV3:
In conf/configure.fv3.{machine} in the FLAGS section set: 
DEBUG = Y

For CICE:
In CICE/bld/Macros.Linux.NEMS.$MACHINE_ID update the FFLAGS:
FFLAGS     := -g -O0 -fp-model precise -convert big_endian -assume byterecl -ftz -traceback   -xHost -I$(NETCDF)/include

For MOM6:
In MOM6/src/mkmf/templates/{$MACHINE_ID}-intel.mk in the FLAGS section set: 
DEBUG = Y
```
## Turning off ESMF PET logs
In parm/model_configure.IN, ESMF PET logs are turned on automatically. To turn off ESMF PET logs, change
```
print_esmf: .true.
```
to
```
print_esmf: .false.
```

## Using ESMF in debug mode

To do this you need to change the loaded ESMF module. The module file location can be found by looking in the conf/before_components.mk file at the CHOSEN_MODULE variable. For computing system **Hera**, the location is modulefiles/hera.intel/fv3_coupled. To use ESMF in debug mode, change
```
module load esmf/8.0.0
```
to
```
module load esmf/8.0.0g
```