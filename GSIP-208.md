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
We propose to add a new property as a `String` field holding a comma separated list of Time/Elevation values specified by the user. The new interface methods will have a default implementation to not break eventually existing implementations.

```
public class DimensionInfo {
   ...

   /**
     * Returns a string specifying a list of comma separated fixed time or elevation values.
     * @return
     */
    default String getFixedValues(){
        return null;
    }

    /**
     * Allows setting a list of fixed dimension values as a list of comma separated fixed time or elevation values.
     */
    default void setFixedValues(String fixedValues){}
}
```
The two method will then be implemented in the `ResourceInfoImpl`and in the `VectorCustomDimensionEntry`classes.

The [DimensionPresentation enum](https://github.com/geoserver/geoserver/blob/6e9e25c0c7cdda9ada9f33f8255130d3afc76801/src/main/src/main/java/org/geoserver/catalog/DimensionPresentation.java#L13) will be updated as well to added the new `FIXED` presentation mode.

The [DimensionHelper](https://github.com/geoserver/geoserver/blob/b76bba7178d3505cd45e318e659c3b32faee4b5e/src/wms/src/main/java/org/geoserver/wms/capabilities/DimensionHelper.java#L40) class will need to be updated in several places (everytime to build the proper dimension presentation in WMS capabilities the DimensionPresentation value is checked).

The Wcs10DescribeCoverageTransformer will be updated to handle the new mode [when encoding the time dimension info](https://github.com/geoserver/geoserver/blob/b76bba7178d3505cd45e318e659c3b32faee4b5e/src/wcs1_0/src/main/java/org/geoserver/wcs/response/Wcs10DescribeCoverageTransformer.java#L403)
Moreover modifications to the following classes are foreseen:
``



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