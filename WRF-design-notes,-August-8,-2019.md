# Mapping to the WRF intermediate file
| WRF File Identifier | Coverage Object Data         
|---------------------|---------------------------------|
| IFV                 | (1)
| HDATE               | (4)
| XFSCT               | (4)
| MAP_SOURCE          | Not Used
| FIELD               | metgrid name  (2)
| UNITS               | metgrid units (2) 
| DESC                | metgrid desc  (2)
| XLVL                | (5)
| NX                  | (6)
| NY                  | (6)
| IPROJ               | (7)
| <RECORD3>           | ?
| IS_WIND_EARTH_REL   | (3)
| SLAB                | (8)
## Notes:

1.  Unclear what goes here
2.  the metgrid name, units and desc will be populated as coverage attributes from vtable metgrid data.
 
3.  Perhaps a command line flag, or will be exposed as a global attribute.  The only place we have this is at the iosp level in netcdf. The user will have to tell us if the u an v grids are relative

### ExampleCoverage code possibilities:

4.  Coverage c = cv.findCoverage("Temperature_isobaric");
    CoverageCoordSys ccs = c.getCoordSys();

    CoverageCoordAxis theDate = ccs.getAxis(AxisType.RunTime);
    String HDATE = theDate.getCalendarDateUnit().toString();

    CoverageCoordAxis fcast = ccs.getAxis(AxisType.Time);

5.  CoverageCoordAxis verticalLevel = ccs.getAxis(AxisType.Pressure)

6.   Coverage c = cv.findCoverage("Temperature_isobaric");
     c.getCoordSys().getHorizCoordSys().getXAxis();
     c.getCoordSys().getHorizCoordSys().getYAxis();
7.   c.getCoordSys().getProjection();

8. Depends of the forcast time and level time, coverage.read(for this time, for this level)

# Required Fields for WRF ungrib processing:
This link provides the answer (kind of): http://www2.mmm.ucar.edu/wrf/users/docs/user_guide_V3/users_guide_chap3.htm#_Required_Meteorological_Fields

This link a little more succinct:
http://www2.mmm.ucar.edu/wrf/OnLineTutorial/Basics/UNGRIB/ungrib_req_fields.php

What needs to be done is see how these match with the Coverage objects. 
