# The new upcoming folder structure...

## cpp/
examples in C++

## python/
Examples using the dumux-rosi Python binding are organised in three sub folders regarding their simulation domain (soil, roots, or coupled).

### soil
bulk soil only (e.g. water and or solute transport)

### roots
root system only (e.g. water or hormone movement within the xylem)

### coupled
root soil interaction models 

### modelparameter
CPlantBox parameters, plant and root only, common folder for all python scripts

### grids
various numerical grids (vtp, dgf, msh, ...), common folder for all python scripts

### grid_generation
scripts for grid generation (TODO) not quite sure what is in there

## doc/
contains documentation 

## dumux/
modifications and additions to DuMux as used in dumux-rosi (usually do not touch)

## test/
will contain python scripts that (unit tests and integration tests)

## scripts/
contains small scripts (e.g. shell scripts, paraview scripts, ...)