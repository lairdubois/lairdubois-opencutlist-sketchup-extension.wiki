# L'Air du Bois : Sketchup Toolbox

This wiki documents and explains how to use the Sketchup plugin for best and most efficient results.

Disclaimer: This is currently work in progress and may change frequently (as of 20180325). A translation to French and German will be provided at a later date.

## Approach

This plugin extracts **bounding boxes** from components or selection of components in a scene to compute length, width and thickness of each piece. By adding material to the components and configuring its parameters, the plugin can find the best raw material matching the dimensions of the pieces and effectively compute a parts list.

This plugin was written with woodworking applications in mind, but may be used for other projects as well.

## Basic Assumptions

To ensure the most meaningful results, a number of assumptions have been made while developing this plugin. It is essential to apply these guidelines:

* Use components for modeling your project (dynamic components are also supported). Only components will appear in the Parts List, although they may be nested in groups.
* Label the definition and the instance of your components, this information will appear in your Parts List.
* Correctly define the local axis of your components to match the grain direction and/or the orientation of the piece in the raw material. Usually length/width or thickness cannot be swapped in wood.
* Apply Sketchup material to your components and configure its parameters through the plugin options.

## Overview

* Installing the Plugin
* Creating and Configuring Components
* Creating and Configuring Materials
* Generating the Parts List
* Options for the Parts List
* If Everything Fails
