These are notes from the design meeting, along with new questions/issues:

# Mapping to the WRF intermediate file
| WRF File Identifier | Coverage Object Data (see notes)        
|---------------------|---------------------------------|
| IFV                 | (1)
| FIELD               | metgrid name  (2)
| UNITS               | metgrid units (2) 
| DESC                | metgrid desc  (2)
| IS_WIND_EARTH_REL   | (3)
| HDATE               | (4)
| XFSCT               | (4)
| XLVL                | (5)
| NX                  | (6)
| NY                  | (6)
| IPROJ               | (7)
| WRF RECORD 3        | ?
| SLAB                | (8)
| MAP_SOURCE          | (9)
## Notes:

1.  The number 5.
2.  the metgrid name, units and desc will be populated as coverage attributes from vtable metgrid data.

In the WRF file creating, these can be pulled From a Coverage object via the coverages attributes:
~~~
String attName = "TT";
  for (Attribute att : cov.getAttributes()) {
    if (attName.equals(att.getShortName()){
        attValue.equals(att.getStringValue()))
     }
  }
~~~
 
3.  Perhaps a command line flag, or will be exposed as a global attribute.  The only place we have this is at the iosp level in netcdf. The user will have to tell us if the u an v grids are relative, setting to false for the time being.

### Examples of using the Coverage object:

4.
~~~
  Coverage c = cv.findCoverage("Temperature_isobaric");
--or--
  for (Coverage cov : cv.getCoverages()){
    //get coverage items as well as the attributes
    CoverageCoordSys ccs = c.getCoordSys();
  
    CoverageCoordAxis theDate = ccs.getAxis(AxisType.RunTime);
    String HDATE = theDate.getCalendarDateUnit().toString();

    CoverageCoordAxis fcast = ccs.getAxis(AxisType.Time);
  }
~~~

5.
~~~
  CoverageCoordAxis verticalLevel = ccs.getAxis(AxisType.Pressure)
~~~

6.
~~~
   Coverage c = cv.findCoverage("Temperature_isobaric");
   c.getCoordSys().getHorizCoordSys().getXAxis();
   c.getCoordSys().getHorizCoordSys().getYAxis();
~~~

7.
~~~
   c.getCoordSys().getProjection();
~~~

8.
This depends of the forecast time and level time,<b>coverage.readData</b> is the method call, this is an example from a netcdf java test driver:
~~~
LatLonRect bbox = new LatLonRect(new LatLonPointImpl(90, -180), new LatLonPointImpl(-90, -90));
SubsetParams params = new SubsetParams().set(SubsetParams.timePresent, true).set(SubsetParams.latlonBB, bbox);
GeoReferencedArray geo = coverage.readData(params);
~~~

9.  This is coming from the coverage Collection, representing the whole:

~~~
CoverageCollection.findAttribute("Originating_or_generating_Center").getStringValue();
~~~ 

# Required Fields for WRF ungrib processing:
We are going to ensure that the "required fields" are present as coverage objects before we create the intermediate file.  What are those fields?

This link provides the [answer](http://www2.mmm.ucar.edu/wrf/users/docs/user_guide_V3/users_guide_chap3.htm#_Required_Meteorological_Fields).

For a little more information: [list](http://www2.mmm.ucar.edu/wrf/OnLineTutorial/Basics/UNGRIB/ungrib_req_fields.php).

What needs to be done is see how these match with the Coverage objects.  For example, there are several fields with <b>Temperature</b>. In an example GRIB file, there are "Temperature_isobaric", "Temperature_sigma", "Temperature_tropopause", "Temperature_maximum_wind" among others.
<ol>
<li>Is only one "Temperature" needed?  If so which one?
<li>Is Temperature_isobaric only needed if "v-component_of_wind_isobaric" is also found in the dataset?
<li>It appears that Temperature, u and v components of wind, geopotential height and RH, are these to be grouped together by pressure values?
<li>The full set of 3d and 2d objects have to be included (i.e. the intermedate file must have both, or can it contain only 3d or 2d)?
</ol>
