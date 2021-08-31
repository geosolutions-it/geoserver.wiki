# GSIP 205 - Add Style to LayerGroup

## Overview

This is a proposal for adding a notion of Style to LayerGroups. By style is meant not an sld but different named configurations, comprising different sets of styles and eventually layers in addition to the default one. From a client point of view this will be like choosing a different style for a layer.

### Proposed By

* Marco Volpini

### Assigned to Release

This proposal is for:
* Geoserver 2.20.1
* GeoServer 2.19.x

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation
The new feature will allow to make uniform the behaviour of layer and layer group, from a client point of view, with respect to the styles parameter.
The new feature will ineed allow any OGC compliant client to choose among new sets of named styles in the capabilities document to get different views of a layer group through a GetMap operation.


## Proposal
### Configuration Changes
We propose to add a new property as a List of LayerGroupStyle. A LayerGroupStyle will have a name and a list of layers and styles (each one applying to a layer). 
The currently available list of layers and styles, defining a layer group, will be kept as the default, while the new ones will be used in case the styles parameter values match one of the named configuration. In this way we don't modify the existing properties constituting the LayerGroup representation.
 As a result `[LayerGroupInfo](https://github.com/geoserver/geoserver/blob/b76bba7178d3505cd45e318e659c3b32faee4b5e/src/main/src/main/java/org/geoserver/catalog/LayerGroupInfo.java#L17)`interface will need to be modified to add:
* Getter and setter for the new property
* New methods `layers(String styleName)` and `styles(String styleName)` in order to retrieve layers and styles according to a named configuration.

### UI Changes

UI wise in the Publishing tab a new section will allow defining such configurations. The new UI component will show a table with a list of existing configuration with buttons to add and delete them.
On addition/modification a table as the one already being used for normal configuration will be provided allowing selecting drawing order and layer styles.
#### UI Mock
![](https://github.com/taba90/images/blob/master/LayerGroupStyle.png)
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



