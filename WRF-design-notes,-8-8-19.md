# Mapping to the WRF intermediate file
| WRF File Identifier | Coverage Object Data         
|---------------------|---------------------------------|
| IFV                 | 
| HDATE               | 
| XFSCT               |
| MAP_SOURCE          | Not Used
| FIELD               | metgrid name  (2)
| UNITS               | metgrid units (2) 
| DESC                | metgrid desc  (2)
| XLVL                |
| NX                  | use CoordinateSystem.getHorizontalCoordSys
| NY                  |
| IPROJ               |
| <RECORD3>           |
| IS_WIND_EARTH_REL   | (3)
| SLAB                | Depends of the forcast time and level time, coverage.read(for this time, for this level)


1.
2.  the metgrid name, units and desc will be populated as coverage attributes from vtable metgrid data. 
3.  Perhaps a command line flag, or will be exposed as a global attribute.  The only place we have this is at the iosp level in netcdf. The user will have to tell us if the u an v grids are relative