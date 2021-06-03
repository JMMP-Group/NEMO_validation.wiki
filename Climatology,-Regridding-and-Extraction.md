This repository also contains three smaller routines for three more general uses. These serve partly as example scripts for using COAsT to achieve these goals.

These are scripts, and don't contain runnable routines like other files on this repository. The variables at the top of `main()` should be modified before running the script to match your system and preferences.

## Climatology

Use `analysis_make_climatology`. This uses the COAsT `CLIMATOLOGY()` class. It can be used for creating monthly, seasonal climatology from NEMO data or observed/reanlysis data. The script contains routines for reading NEMO and OSTIA data into the correct format.

## Regridding

This makes use of the XESMF package, which will need to be installed in addition to the COAsT requirements. It can be used for regridding NEMO data onto a regular grid. As it stands, the script is set up to regrid NEMO data onto the OSTIA grid.

## Extraction

This is a simple script for using COAsT to extract time series at longitude/latitude locations. It uses a nearest neighbour interpolation to find the nearest wet point (if mask is provided).