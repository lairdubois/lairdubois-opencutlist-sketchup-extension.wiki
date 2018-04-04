## The Definition

When creating a component with _Make Component..._, you may:

* give the component definition a name by replacing the default text (usually _Component#1_), and
* set the component axes

These parameters may be changed at a later time, but the **OpenCutList** will use them to describe the part in the Parts List and to retrieve its dimensions. It is important to correctly set the component axes to convey the correct grain direction to the plugin. By default, the component axes are parallel to the model axes, but this is most likely not the intention of the user.

## The Description

A component may be reused multiple times in a project, therefore you can label the **Instance** and this information will also appear in the Parts List.

## The Bounding Box

Every component has an enclosing bounding box defined by the extent of the object along the component axes.

The **length** of this box is represented along the **red** axis, the **width** along the **green** and the **thickness** along the **blue** axis. If the components axes are set incorrectly, this may lead to a wrong interpretation of the dimensions of the component.

If you are not familiar with the bounding box, checkout this video [SketchUp Skill Builder: Group axis and bounding box](https://www.youtube.com/watch?v=2UnzHwAt7mc).

## Working with Dynamic Components

This plugin also takes into account scaling of components or dynamic components. Although the description of the parts will be the same, they will appear on different lines of the Parts List.