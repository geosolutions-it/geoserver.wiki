# GSIP 205 - Add Style to LayerGroup

## Overview

This is a proposal for adding a notion of Style to LayerGroups. By style is meant not an sld but different named configurations, comprising different sets of styles and eventually layers, in addition to the default one. From a client point of view this will be like choosing a different style for a layer through the `styles `parameter in `GetMap ` operations.
The functionality will be available for layer group with mode SINGLE or OPAQUE only, since TREE Groups can have show only one tree in capabilities.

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
The new feature will allow to make uniform the behaviour of layer and layer group, from a client point of view, with respect to the GetMap `styles ` parameter.
We will indeed allow any OGC compliant client to choose among new sets of named styles in the capabilities document to get different views of a layer group through a GetMap operation.

## Proposal
### Configuration Changes
We propose to add a new property as a List of LayerGroupStyle. A LayerGroupStyle will have a name and a list of layers and styles (each one applying to a layer). Eg.

```
public class LayerGroupStyle {
   private String name;
   private List<PublishedInfo> publishable;
   private List<StyleInfo> styles;
   
   // getters and setters for class attributes.
   ...

   // returns the list of all layers comprising also those contained in nested groups.
   public List<LayerInfo> layers(){
      ...
   }
   
   // returns the list of styles for rendering.
   public List<StyleInfo> styles(){
      ...
   }
}
```

The currently available list of layers and styles, defining a layer group, will be kept as the default, while the new ones will be used in case the styles parameter values match one of the named configuration. In this way we don't modify the existing properties constituting the LayerGroup representation.
 As a result `[LayerGroupInfo](https://github.com/geoserver/geoserver/blob/b76bba7178d3505cd45e318e659c3b32faee4b5e/src/main/src/main/java/org/geoserver/catalog/LayerGroupInfo.java#L17)`interface will need to be modified to add:
* Getter and setter for the new property
* New methods `layers(String styleName)` and `styles(String styleName)` in order to retrieve layers and styles according to a named configuration. Eg.

```
public interface LayerGroupInfo extends PublishedInfo {
  ...

  List<LayerGroupStyle> getLayerGroupStyles();

  void setLayerGroupStyles(List<LayerGroupStyle> styles);
  
  // return publishable objects
  List<PublishedInfo> getLayers(String groupStyleName);
  
  // get StylesInfo of contained layers
  List<StyleInfo> getStyles(String groupStyleName);

  // return only layers expanding contained groups if present
  List<LayerInfo> layers(String groupStyleName);

  // all styles for rendering
  List<StyleInfo> styles(String groupStyleName);
  
  ...
}
```

Moreover modifications to the following classes are foreseen:
``
* [XStreamPersister](https://github.com/geoserver/geoserver/blob/a07803b77257772501a309d6e7393b90f2cae8ac/src/main/src/main/java/org/geoserver/config/util/XStreamPersister.java) a new converter will be added to handle the new configuration object (`LayerGroupStyle`) marshalling and unmarshalling.
* [GetMapKvpRequestReader](https://github.com/geoserver/geoserver/blob/c845b9d8702790f279bde9de042e3b3e7ec64bf0/src/wms/src/main/java/org/geoserver/wms/map/GetMapKvpRequestReader.java#L520) to resolve the style names to the proper group style/configuration.
* [LayerGroupHandler](https://github.com/geoserver/geoserver/blob/4b6bcccb5157923d561cdbe52d1aa1f0d1774cf1/src/main/src/main/java/org/geoserver/catalog/LayerGroupHelper.java#L40) addition of some utility methods to retrieve the layers and styles from a configuration.
* WMS GetCapabilities translators will be modified to list the named configurations as styles of a layer group.
* GetLegendGraphic will need to be modified. In particular the new styles/configurations will need to be handled properly in the GetLegendGraphicKvpParser when retrieving [layer](https://github.com/geoserver/geoserver/blob/c845b9d8702790f279bde9de042e3b3e7ec64bf0/src/wms/src/main/java/org/geoserver/wms/legendgraphic/GetLegendGraphicKvpReader.java#L176) and [styles](https://github.com/geoserver/geoserver/blob/c845b9d8702790f279bde9de042e3b3e7ec64bf0/src/wms/src/main/java/org/geoserver/wms/legendgraphic/GetLegendGraphicKvpReader.java#L489).
* GetFeatureInfo support should not require any additional modification since the [GetFeatureInfoKvpReader extends the GetMap one](https://github.com/geoserver/geoserver/blob/4f04d65c4bef761d20666bf600ffb550d8010925/src/wms/src/main/java/org/geoserver/wms/featureinfo/GetFeatureInfoKvpReader.java#L38).

### UI Changes

UI wise in the Publishing tab a new section will allow defining such configurations if selected mode is SINGLE or OPAQUE. 
We have foressen two possible way to organize the UI section.

#### Option 1
The new UI component will show a table with a list of existing configuration with buttons to add and delete them. By clicking on the name the style/configuration will be available for editing.
On addition/modification a table, as the one already being used for normal configuration, will be provided allowing selecting drawing order, layer, styles.
##### UI Mock
![](https://github.com/taba90/images/blob/master/LayerGroupStyle1.png)

#### Option 2
The new UI component will show only a list of sequential table each one showing the style/configuration, each one allowing to select drawing order, layer and styles.
##### UI Mock
![](https://github.com/taba90/images/blob/master/LayerGroupStyle2.png)

Option 2 looks the preferred way to implement the UI since this will make it simplier for the user, as well as code wise, to add multiple styles/configurations in a single session.

### REST API

The List<LayerGroupStyle> property will be optional  and none of the preexisting properties will be modified.

### Backwards Compatibility
Even if a core configuration object will be modified, the new configuration properties will be optional, thus the modification is backward compatible.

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



