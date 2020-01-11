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
### Geometry
#### WazeWrap.Geometry.isLonLatInMapExtent
Checks if the given lan/lon point is on screen
#### WazeWrap.Geometry.isGeometryInMapExtent
Checks if the given geometry point is on screen
#### WazeWrap.Geometry.calculateDistance
Calculates the distance between given points, returned in meters
#### WazeWrap.Geometry.findClosestSegment
Finds the closest on-screen drivable segment to the given point, ignoring PLR and PR segments if the options are set.
### Model
#### WazeWrap.Model.getAllRoundaboutSegmentsFromObj
Returns an array of segment IDs for all segments that make up the roundabout the given segment is part of.
#### WazeWrap.Model.getAllRoundaboutJunctionNodesFromObj
Returns an array of all junction nodes that make up the roundabout.
#### WazeWrap.Model.isRoundaboutSegmentID
Checks if the given segment ID is a part of a roundabout.
#### WazeWrap.Model.isRoundaboutSegmentObj
Checks if the given segment Object is a part of a roundabout.
#### WazeWrap.Model.getOnscreenSegments
Returns an array of all segments in the current extent.
#### WazeWrap.Model.onModelReady
Defers execution of a callback function until the WME map and data model are ready. Call this function before calling a function that causes a map and model reload, such as W.map.moveTo(). After the move is completed the callback function will be executed.
#### WazeWrap.Model.RouteSelection
Retrieves a route from the Waze Live Map.
### Utilities
#### WazeWrap.Util.waitForElement
Function to defer function execution until an element is present on.
#### WazeWrap.Util.mapReady
Function to track the ready state of the map.
#### WazeWrap.Util.modelReady
Function to track the ready state of the model.
#### WazeWrap.Util.OrthogonalizeGeometry
Returns orthogonalized geometry for the given geometry and threshold.
#### WazeWrap.Util.findSegment
Returns the general location of the segment queried.
#### WazeWrap.Util.findVenue
Returns the location of the venue queried.
### Interface
#### WazeWrap.Interface.Shortcut(String name, String desc, String group, String title, String shortcut, Function callback, Object scope)
Creates a keyboard shortcut for the supplied callback event.
#### WazeWrap.Interface.Tab(String name, String content, Function callback, Object context)
Creates a tab in the side panel.
#### WazeWrap.Interface.AddLayerCheckbox(String group, String checkBoxText, Bool checked, Function callback, Object layer)
Creates a checkbox in the layer menu.
#### WazeWrap.Interface.ShowScriptUpdate(String scriptname, String version)
Shows the script update window with the given update text.