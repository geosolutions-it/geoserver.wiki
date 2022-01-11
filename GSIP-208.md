# GSIP 205 - Add the possibility to use fixed values in Capabilites for Dimension metadata

## Overview

This is a proposal for adding a the possibility to configure a fixed list or interval of Time/Elevation dimensions on the LayerConfiguration page. The new functionality will give the possibility to improve the performance of GetCapabilities request when dealing with large dataset: multiple queries are indeed performed to the datasource to request the unique values of time for presentation mode LIST and to compute the MAX and MIN for INTERVAL modes. Allowing to specify a fixed date range or list of values will cause a performance improvement for all the GetCapabilities request dealing with the Dimension values.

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
    default String getFixedDimensionValue(){
        return null;
    }

    /**
     * Allows setting a list of fixed dimension values as a list of comma separated fixed time or elevation values.
     */
    default void setFixedDimensionValue(String fixedDimensionValue){}
}
```
The two method will then be implemented in the `ResourceInfoImpl`and in the `VectorCustomDimensionEntry`classes.

The new property will be represented on the UI from a TextArea hidden by default that can be optionally used to provide fixed dimensions as a list of comma separated values for all the three different presentation mode **List**, **Continuos interval** and **Interval and Resolution**. 

![Mock of fixed Dimension value](https://user-images.githubusercontent.com/46672505/148935330-7affd576-5ab5-447e-804c-dd7663540db8.png)

The string passed will be validated to be a valid time or elevation value and as well to be consistent with the selected presentation mode. It will be clearly documented that no validation will be applied to check that the fixed dimension string matches the actual data and that the user should be the one taking care of providing/keeping a list/interval of values aligned with the ones in the dataset. 

Moreover changes in the following classes are foreseen:

* WMS class will be modified to be able to [get the values using the fixed string if present](https://github.com/geoserver/geoserver/blob/6271215f3acd462b51eb11227e495db663f5c1d7/src/wms/src/main/java/org/geoserver/wms/WMS.java#L1766).

* [ReaderDimensionAccessor](https://github.com/geoserver/geoserver/blob/0360a99be35f5e68c05d8ae0ad1fdb60d8736448/src/main/src/main/java/org/geoserver/catalog/util/ReaderDimensionsAccessor.java#L125) to get time/elevation values from the fixed value class in case it is present.


* Wcs10DescribeCoverageTransformer will be updated to handle the fixed value [when encoding the time dimension info](https://github.com/geoserver/geoserver/blob/b76bba7178d3505cd45e318e659c3b32faee4b5e/src/wcs1_0/src/main/java/org/geoserver/wcs/response/Wcs10DescribeCoverageTransformer.java#L403) and [the elevation dimension](https://github.com/geoserver/geoserver/blob/2a9358be33a65b22afe734749df67383bd0837cb/src/wcs1_0/src/main/java/org/geoserver/wcs/response/Wcs10DescribeCoverageTransformer.java#L562)

* [WCSDimensionHelper in WCS2_0 package](https://github.com/geoserver/geoserver/blob/a634daa9f243c818e1e7ae8ea3504f803676aa19/src/wcs2_0/src/main/java/org/geoserver/wcs2_0/response/WCSDimensionsHelper.java), see also the [GMLTransformer](https://github.com/geoserver/geoserver/blob/0f3672620436a685b29c8f0f5c3348e04a8aca75/src/wcs2_0/src/main/java/org/geoserver/wcs2_0/response/GMLTransformer.java#L291).

* [the Dimension class](https://github.com/geoserver/geoserver/blob/723435effb36b051710e504c8a80c9e68685629a/src/extension/wmts-multi-dimensional/src/main/java/org/geoserver/gwc/wmts/dimensions/Dimension.java#L313) in the wmts-multidimensional extension will be modified to retrieve domain values from the fixed string in the DimensionInfo.


### Backwards Compatibility
Even if a core configuration object will be modified, the new configuration property will be optional, thus the modification is addittive and is backward compatible.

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