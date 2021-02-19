# GSIP 201 - Support for schemaless features

## Overview
Currently GeoServer/GeoTools are built around the assumption about the existance of a  fixed schema upfront for the data. This caused for instance the need for the MongoDB datastore to create a Schema based on all the document held by the collection before being able to server any feature.
To handle such cases we would like to propose the addition of **SchemalessType** concept to GeoServer. 
By **SchemalessType ** we mean a ComplexType/FeatureType implementation that allows the addition/update/removal of descriptors, contrary to the currently existing- [ComplexType implementation](https://github.com/geotools/geotools/blob/b3291d4b0cf26ad55b9a45344448eedf518a1bbf/modules/library/main/src/main/java/org/geotools/feature/type/ComplexTypeImpl.java#L76). 
Its introduction is meant to support the serving of features that doesn't have a schema defined upfront, as in the mongodb case where each document might have a different set of attributes.
Is is worth mentioning that modifiable feature type is not a completely new concept for GeoServer since already exists a [FeatureType implementation ](https://github.com/geotools/geotools/blob/a3d5e5280c2e9ac977b622da483e1a0cb66fde07/modules/extension/app-schema/app-schema/src/main/java/org/geotools/data/complex/config/NonFeatureTypeProxy.java#L43) that in theory allows desciptors to be updated.

## Techincal Approach

Currently when building a feature it is assumed that a feature type is available. This is manifested in the geotools code by the fact that the [PropertyImpl class ](https://github.com/geotools/geotools/blob/1b4c81fc632b4c0a106593a957925f57861e5a9d/modules/library/main/src/main/java/org/geotools/feature/PropertyImpl.java#L45)throws an exception if the descriptor is null.

The new **SchemalessFeatureType** will help to overcome this limitation, by allowing to build a feature type along the features building process, and its update one a new feature with attribute not already added to the schema is found during the streaming process.

The identified impediment to the introduction of the Schemaless concept are listed below with the proposed solution.

### PropertyNames validation

Property names are often evaluated against the FeatureType to perform a validation before they are evaluated against a Feature.

The crucial points where validation occurs are, on the GeoServer side in the [GetMapKvpRequestReader](https://github.com/geoserver/geoserver/blob/4f04d65c4bef761d20666bf600ffb550d8010925/src/wms/src/main/java/org/geoserver/wms/map/GetMapKvpRequestReader.java#L1266) and in the [StreamingRenderer](https://github.com/geotools/geotools/blob/master/modules/library/render/src/main/java/org/geotools/renderer/lite/StreamingRenderer.java#L2359) on GeoTools.

We need a way to make the validation uneffective since following a Schemaless approach means to not being able to provide a Schema upfront the features building process.

The proposed solution to overcome the issue is a new [PropertyAccessor](https://github.com/geotools/geotools/blob/e04352a97814d2abf9491c5494e582c776744679/modules/library/main/src/main/java/org/geotools/filter/expression/PropertyAccessor.java#L24) implementation that would check the object against which the property name is being evaluated returning a [ComplexType anyType](https://github.com/geotools/geotools/blob/80a5e97c3858d5adb782e691e2f4f345d058a781/modules/library/main/src/main/java/org/geotools/feature/AttributeBuilder.java#L54) as a result, thus avoiding the validation checks to fail.


Blocking Unsupported GetFeature requests

Schemaless features are likely to be a problem for GML and other output formats. Thus an exception needs to be thrown for a GetFeature request when asking schemaless features with unsupported output formats.

The foreseen solution is to modify the [canHandleInternal method of the WFSGetFeatureOutputFormat class](https://github.com/geoserver/geoserver/blob/b76bba7178d3505cd45e318e659c3b32faee4b5e/src/wfs/src/main/java/org/geoserver/wfs/WFSGetFeatureOutputFormat.java#L185) to retrieve the feature type and returning false if it is found to be a SchemalessFeatureType. 
Then the single implementation will override it to allow or not allow for it.


A schemaless feature will not have a schema defined upfront, each feature read from the datastore may have a different set of attributes ...

### Proposed By

Nuno Oliveira
Marco Volpini

### Assigned to Release

This proposal is for GeoServer 2.15-beta.

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

## Proposal

### Backwards Compatibility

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