## The Definition

Instances of components in Sketchup with same thickness and same material become parts in **OpenCutList**.

When creating a component with _Make Component..._, you may:

* give the component definition a **name** by replacing the default text (usually _Component#1_) or leave the default identification.
* set the component axes or rely on the default Sketchup behaviour, which sets the component axes parallel to the model axes. The global option of the extension, __Automatic orientation of parts__, will then interpret the 3 dimensions of parts such that the largest dimension is __length__ and the smallest dimension is __thickness__, the third dimension becoming __width__.

It is important to correctly set the component axes to convey the desired grain direction to **OpenCutList**. With the default Sketchup behaviour you may get unexpected results, as in the case of a short but wide part. 

These parameters may be changed at a later time, but **OpenCutList** will use them to describe the part in the Parts List and to retrieve its dimensions. 

## The Description

A component may be reused multiple times in a model, therefore you can label the **instance**. This label will also appear in the Parts List.

## The Bounding Box

Every component has an enclosing bounding box defined by the extent of the object along the component axes.

The **length** of this box is represented along the **red** axis, the **width** along the **green** and the **thickness** along the **blue** axis. If the components axes are set incorrectly, this may lead to a wrong interpretation of the dimensions of the component.

If you are not familiar with the bounding box, checkout this video [SketchUp Skill Builder: Group axis and bounding box](https://www.youtube.com/watch?v=2UnzHwAt7mc).

## Working with Scaled Components

**OpenCutList** also takes into account scaling of components. Although the description of the parts will be the same, they will appear on different lines of the Parts List.