The "Flexible Open Geographies" (FOG) application is a generic open source version of the neighbourhoods application under development to replace the current natural neighbourhoods at http://neighbourhoods.esd.org.uk/

It lets a user:
- define area types (eg partnership area, town centre)
- define areas of each type (eg Cheshire East local area partnership neighbourhoods, Crystal Palace)
- upload metrics for areas
- download metrics which (subject to how areas are defined)  can be generated on the fly by aggregation of metrics for child areas
- reference URIs for areas and area types, following standard Linked Open Data practice

Unlike the original Natural Neighbourhoods application, FOG allows areas to cut across local authority boundaries.  Areas can also be defined natively from their geographic shapes, as an alternative to defining them from component smaller areas.

The chart.html, table.html and maps.html files provide sample applications that call the API to calculate and display metrics.

All queries can be addressed to support@esd.org.uk
