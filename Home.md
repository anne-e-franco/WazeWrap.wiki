# Welcome to the WazeWrap wiki!

## Overview
A base library for WME script writers: WazeWrap makes it easier for other WME scripts to function and operate.

## Known Scripts utilizing WazeWrap
* WMEPH
* WME Been There
* WME Enhanced Search
* WME FC Layer
* WME GIS Layers
* WME GPS Track View
* WME ME
* WME Open Other Maps
* WME Outreach Checker
* WME Place Harmonizer
* WME Place Interface Enhancements (WME PIE)
* WME Route Speeds
* WME Simplify Place Geometry
* WME URComments-Enhanced
* WME Wide-Angle Lens
## Features / Key Methods
### Utilities
#### WazeWrap.Geometry.isLonLatInMapExtent
#### WazeWrap.Geometry.isGeometryInMapExtent
#### WazeWrap.Geometry.calculateDistance
#### WazeWrap.Geometry.findClosestSegment
#### WazeWrap.Model.getAllRoundaboutSegmentsFromObj
#### WazeWrap.Model.getAllRoundaboutJunctionNodesFromObj
#### WazeWrap.Model.isRoundaboutSegmentID
#### WazeWrap.Model.isRoundaboutSegmentObj
#### WazeWrap.Model.getOnscreenSegments
#### WazeWrap.Model.onModelReady
#### WazeWrap.Model.RouteSelection
#### WazeWrap.Util.waitForElement
#### WazeWrap.Util.mapReady
#### WazeWrap.Util.modelReady
#### WazeWrap.Util.OrthogonalizeGeometry
#### WazeWrap.Util.findSegment
#### WazeWrap.Util.findVenue
### Interface
#### WazeWrap.Interface.ShowScriptUpdate(String scriptname, String version)
#### WazeWrap.Interface.AddLayerCheckbox(String group, String checkBoxText, Bool checked, Function callback, Object layer)
#### WazeWrap.Interface.Tab(String name, String content, Function callback, Object context)
#### WazeWrap.Interface.Shortcut(String name, String desc, String group, String title, String shortcut, Function callback, Object scope)