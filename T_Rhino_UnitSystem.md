# UnitSystem Enumeration
 

ON::LengthUnitSystem identifies a length unit system United States customary length units references: http://www.nist.gov/pml/wmd/metric/upload/frn-59-5442-1959.pdf http://en.wikipedia.org/wiki/United_States_customary_units http://en.wikipedia.org/wiki/International_yard_and_pound

**Namespace:**&nbsp;<a href="N_Rhino">Rhino</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public enum UnitSystem
```

**VB**<br />
``` VB
Public Enumeration UnitSystem
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.UnitSystem.None">**None**</td><td>0</td><td>ON::LengthUnitSystem::None indicates no length unit system. The scale factor when converting between a specified unit system and None is always 1.0. ON::LengthUnitSystem::None is used as a unit system for models and instance defitions that should be imported or referenced with no scaling applied.</td></tr><tr><td /><td target="F:Rhino.UnitSystem.Angstroms">**Angstroms**</td><td>12</td><td>1 angstroms = 1.0e-10 meters</td></tr><tr><td /><td target="F:Rhino.UnitSystem.Nanometers">**Nanometers**</td><td>13</td><td>1 nanometer = 1.0e-9 meters</td></tr><tr><td /><td target="F:Rhino.UnitSystem.Microns">**Microns**</td><td>1</td><td>1 micron = 1.0e-6 meters</td></tr><tr><td /><td target="F:Rhino.UnitSystem.Millimeters">**Millimeters**</td><td>2</td><td>1 millimeter = 1.0e-3 meters</td></tr><tr><td /><td target="F:Rhino.UnitSystem.Centimeters">**Centimeters**</td><td>3</td><td>1 centimeter = 1.0e-2 meters</td></tr><tr><td /><td target="F:Rhino.UnitSystem.Decimeters">**Decimeters**</td><td>14</td><td>1 decimeter = 1.0e-1 meters</td></tr><tr><td /><td target="F:Rhino.UnitSystem.Meters">**Meters**</td><td>4</td><td>SI meter length unit</td></tr><tr><td /><td target="F:Rhino.UnitSystem.Dekameters">**Dekameters**</td><td>15</td><td>1 dekameter = 1.0e+1 meters</td></tr><tr><td /><td target="F:Rhino.UnitSystem.Hectometers">**Hectometers**</td><td>16</td><td>1 hectometer = 1.0e+2 meters</td></tr><tr><td /><td target="F:Rhino.UnitSystem.Kilometers">**Kilometers**</td><td>5</td><td>1 kilometer = 1.0e+3 meters</td></tr><tr><td /><td target="F:Rhino.UnitSystem.Megameters">**Megameters**</td><td>17</td><td>1 megameter = 1.0e+6 meters</td></tr><tr><td /><td target="F:Rhino.UnitSystem.Gigameters">**Gigameters**</td><td>18</td><td>1 gigameter = 1.0e+9 meters</td></tr><tr><td /><td target="F:Rhino.UnitSystem.Microinches">**Microinches**</td><td>6</td><td>1 microinches = 2.54e-8 meters = 1.0e-6 inches</td></tr><tr><td /><td target="F:Rhino.UnitSystem.Mils">**Mils**</td><td>7</td><td>1 mil = 2.54e-5 meters = 0.001 inches</td></tr><tr><td /><td target="F:Rhino.UnitSystem.Inches">**Inches**</td><td>8</td><td>1 inch = 0.0254 meters = 1/12 foot</td></tr><tr><td /><td target="F:Rhino.UnitSystem.Feet">**Feet**</td><td>9</td><td>1 foot = 0.3048 meters (12 inches)</td></tr><tr><td /><td target="F:Rhino.UnitSystem.Yards">**Yards**</td><td>19</td><td>1 foot = 0.3048 meters = 12 inches</td></tr><tr><td /><td target="F:Rhino.UnitSystem.Miles">**Miles**</td><td>10</td><td>1 US statute mile = 1609.344 meters = 5280 feet</td></tr><tr><td /><td target="F:Rhino.UnitSystem.PrinterPoint">**PrinterPoint**</td><td>20</td><td /></tr><tr><td /><td target="F:Rhino.UnitSystem.PrinterPica">**PrinterPica**</td><td>21</td><td /></tr><tr><td /><td target="F:Rhino.UnitSystem.NauticalMile">**NauticalMile**</td><td>22</td><td /></tr><tr><td /><td target="F:Rhino.UnitSystem.Astronomical">**Astronomical**</td><td>23</td><td /></tr><tr><td /><td target="F:Rhino.UnitSystem.Lightyears">**Lightyears**</td><td>24</td><td /></tr><tr><td /><td target="F:Rhino.UnitSystem.Parsecs">**Parsecs**</td><td>25</td><td>1 parsec = 3.08567758e+16 meters References: http://en.wikipedia.org/wiki/Parsec (3.08567758e+16 meters) http://units.nist.gov/Pubs/SP811/appenB9.htm (3.085678e+16)</td></tr><tr><td /><td target="F:Rhino.UnitSystem.CustomUnitSystem">**CustomUnitSystem**</td><td>11</td><td /></tr></table>

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino">Rhino Namespace</a><br />