# Multi-Scale Ultra High Resolution (MUR) Sea Surface Temperature (SST)

https://podaac.jpl.nasa.gov/dataset/MUR-JPL-L4-GLOB-v4.1

**File type**

netCDF-4

**Dataset size** 

Each day has own file. For example, one day has 2022-01-30's netCDF-4 file was 761.4 MB 

**Data Type**

Gridded raster (time, lat, lon), via merged several Level-2 satellite SST with in-situ observations

**Time Range**

2002-05-31 - present

**Geographic Scope**

Global

**Geographic Resolution**

1km

**Vertical Resolution**

NA

**Grid Size**

A single day's (time, lat, lon) file: (1 x 800 x 2125)

**Projection**

Lat/Lon (WGS 84)

**Variables (name, unit, dimensions)**

L4 product is a grid of (time, lat, lon) with the following at each grid point: 

- analysed_sst, kelvin
- analyzed_error, kelvin
- sea_ice_fraction, [0, 1]
- mask to indicate land/ice/lake, integer flag
- sea_ice_fraction_error, [0, 1], optional

**Copyright / Use Restrictions**

[Freely available](https://podaac.jpl.nasa.gov/CitingPODAAC)

**Related Publications**

[Chin, T. M., Vazquez-Cuervo, J., & Armstrong, E. M. (2017). A multi-scale high-resolution analysis of global sea surface temperature. Remote sensing of environment, 200, 154-169.](https://doi.org/10.1016/j.rse.2017.07.029)

**AI2ES use cases**

The AI2ES coastal team uses the SST data for fog prediction studies including [FogNet](https://gridftp.tamucc.edu/fognet/)