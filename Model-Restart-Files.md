The restart files are located at /scratch1/NCEPDEV/nems/emc.nemspara/RT/FV3-MOM6-CICE5 on Hera. 
 
  1. [FV3 restart files](#FV3-restart-files)
  1. [MOM6 restart files](#MOM6-restart-files)
  1. [CICE5 restart files](#CICE5-restart-files)
  1. [Mediator restart files](#Mediator-restart-files)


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
## MOM6 restart files
For cold start runs, the restart file is:
```
MOM6_IC_TS.nc (T and S only)
```
For warm start runs, the restart files are:
```
MOM.res_1.nc
MOM.res_2.nc
MOM.res_3.nc
MOM.res.nc
```
## CICE5 restart files
For cold start runs, the restart file is:
```
cice5_model_0.25.res_2016100300.nc
```
For restart runs after the model has run for one day from 2016-10-03-00000, the restart files are:
```
iced.2016-10-04-00000.nc
ice.restart_file
```
## Mediator restart files
The mediator restart file are:
```
mediator_FBaccumAtmOcn_restart.nc
mediator_FBaccumAtm_restart.tile1.nc
mediator_FBaccumAtm_restart.tile2.nc
mediator_FBaccumAtm_restart.tile3.nc
mediator_FBaccumAtm_restart.tile4.nc
mediator_FBaccumAtm_restart.tile5.nc
mediator_FBaccumAtm_restart.tile6.nc
mediator_FBaccumHyd_restart.nc
mediator_FBaccumIce_restart.nc
mediator_FBaccumLnd_restart.nc
mediator_FBaccumOcn_restart.nc
mediator_FBAtm_a_restart.tile1.nc
mediator_FBAtm_a_restart.tile2.nc
mediator_FBAtm_a_restart.tile3.nc
mediator_FBAtm_a_restart.tile4.nc
mediator_FBAtm_a_restart.tile5.nc
mediator_FBAtm_a_restart.tile6.nc
mediator_FBAtmOcn_o_restart.nc
mediator_FBHyd_h_restart.nc
mediator_FBIce_i_restart.nc
mediator_FBLnd_l_restart.nc
mediator_FBOcn_o_restart.nc
mediator_scalars_restart.txt
```