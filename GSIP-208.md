# GSIP 205 - Add a Fixed Presentation Mode to Layer Dimension Configuration

## Overview

This is a proposal for adding a the possibility to configure a fixed list or interval of Time/Elevation dimensions as a new Presentation Mode on the LayerConfiguration page. The new functionality comes from the possibility to improve the performance on GetCapabilities request when dealing with large dataset: multiple queries are indeed performed to the datasource to request the unique values of time for presentation mode LIST and to compute the MAX and MIN for INTERVAL modes. Allowing to specify a fixed date range or list of values will cause a performance improvement for all the GetCapabilities request dealing with the Dimension values.

### Proposed By

* Marco Volpini

### Assigned to Release

This proposal is for:
* Geoserver 2.27-RC

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation
The new feature will cause a singificant performance improvement for all the GetCapabilities requests dealing with the dimension informations, expecially in case of large dataset since no datasource querying will be needed to retrieve min/max or unique values.

## Proposal
### Configuration Changes
We propose to add a new property as a `String` to hold the fixed dimension value to the DimensionInfo interface. New interface methods will have a default implementation to not break eventually existing implementations.

```
public class DimensionInfo {
   ...

   /**
     * Returns a string specifying a list of comma separated fixed time or elevation values.
     * @return
     */
    default FixedDimensionValue getFixedDimensionValue(){
        return null;
    }

    /**
     * Allows setting a list of fixed dimension values as a list of comma separated fixed time or elevation values.
     */
    default void setFixedDimensionValue(FixedDimensionValuefixedValue){}
}
```
The two method will then be implemented in the `ResourceInfoImpl`and in the `VectorCustomDimensionEntry`classes.

The new property will be represented on the UI from a TextArea hidden by default that can be optional used to provide fixed values for all the three different presentation mode **List**, **Continuos interval** and **Interval and Resolution**. The string passed will be validated to be a valid time or elevation value and as well to be consistent with the selected presentation mode. The user should fill the text area with a comma separated list of dimension values.

The [DimensionHelper](https://github.com/geoserver/geoserver/blob/b76bba7178d3505cd45e318e659c3b32faee4b5e/src/wms/src/main/java/org/geoserver/wms/capabilities/DimensionHelper.java#L40) class will need to be updated in several places (everytime to build the proper dimension presentation in WMS capabilities the DimensionPresentation value is checked).

The WMS class to [get the values using the new mode](https://github.com/geoserver/geoserver/blob/6271215f3acd462b51eb11227e495db663f5c1d7/src/wms/src/main/java/org/geoserver/wms/WMS.java#L1766) 

The [ReaderDimensionAccessor](https://github.com/geoserver/geoserver/blob/0360a99be35f5e68c05d8ae0ad1fdb60d8736448/src/main/src/main/java/org/geoserver/catalog/util/ReaderDimensionsAccessor.java#L125) will be modified to get time/elevation values from the fixed value class in case it is present.
The Wcs10DescribeCoverageTransformer will be updated to handle the new mode [when encoding the time dimension info](https://github.com/geoserver/geoserver/blob/b76bba7178d3505cd45e318e659c3b32faee4b5e/src/wcs1_0/src/main/java/org/geoserver/wcs/response/Wcs10DescribeCoverageTransformer.java#L403) as well as the [the GMLTransformer in WCS2_0 package](https://github.com/geoserver/geoserver/blob/0f3672620436a685b29c8f0f5c3348e04a8aca75/src/wcs2_0/src/main/java/org/geoserver/wcs2_0/response/GMLTransformer.java#L483).

UI wise a new text area along with a checkbox to tell GeoServer if we are in presence of a List or interval fixed value will be added when FIXED presentation mode is selected:





### Backwards Compatibility
Even if a core configuration object will be modified, the new configuration property will be optional, thus the modification is backward compatible.

## Feedback

## Voting

Project Steering Committee:

* Alessio Fabiani:
* Andrea Aime:
* Ian Turton:
* Jody Garnett:
* Jukka Rahkonen:
* Kevin Smith:
* Simone Giannecchini:
* Torben Barsballe:
* Nuno Oliveira:

## Links
* [Jira Ticket]
* [pull request]