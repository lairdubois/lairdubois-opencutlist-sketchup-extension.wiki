# Options

Several options are available to parametrize the Parts List. A small help button next to the option gives a brief explanation.

The parts are **always grouped by type of material and thickness**, but you may select a different ordering inside a group of parts or have the dimension columns in a different order. For example, when cutting sheet good on a panel saw, it is sometimes easier to have the _width_ as first column instead of _length_.

# Menus

There are several menus on the page. At the top right, there is the options menu. On the right side of the title bar of each group, there is also a menu. Each line in the grouped parts can be clicked to open a properties window.

# Summary

The top summary will list an overview of the parts grouped by Material/Thickness with useful information for buying the lumber/sheets. The groups are always listed in decreasing order of thickness.

When the model units are metric, the square meter and cubic meter information is given. When the model units are not metric (fractional, decimal inches, ...), the information is given in feet, square feet and board foot.

<img src="https://github.com/mobilarte/lairdubois-opencutlist-sketchup-extension/blob/wiki-docs/docs/img/img_10.png" alt="Parts List" width="650">

The summary lists **rough** dimensions based upon the oversizes that were configured in the Materials. **Beware**: depending on how warped rough-sawn boards are, these oversizes may not be sufficient to get the final dimensions out of your pieces.

# Hiding the Units

The units of pieces are displayed when the model has been configured to show them (`Window -> Model Info -> Units`) and to hide them when so configured. However the summary will always show the unit of the model at the top, next to the filename and date.

# Properties of Parts

Some properties of parts in the list can be edited directly from the Parts List. The description (but not the instance) of the component and the material assigned to the part. Furthermore, one can define that the _length_ or (exclusively) _width_ attribute should be summable. In this case, the rough dimensions will be summed up and shown in the rough dimension column.

<img src="https://github.com/mobilarte/lairdubois-opencutlist-sketchup-extension/blob/wiki-docs/docs/img/img_9.png" alt="Properties of Parts" width="350">


<img src="https://github.com/mobilarte/lairdubois-opencutlist-sketchup-extension/blob/wiki-docs/docs/img/img_8.png" alt="Summary of Parts" width="650">

# Highlighting Parts

A long list of parts may contain components for which there is little information, finding them in the model can sometimes be tedious. Therefore parts can be highlighted from the properties window _Highlight the part in the model_ of the part. 

# Numbering of Parts

Parts can be enumerated with letters `A, B, C, ...` or with numbers. The enumeration can be global for the Parts List or on a per group basis. The **enumeration of parts can be saved**, so as not to overwrite part numbers/identifications when adding components in the future.

# Exporting

The Parts List can be exported to **.csv** file for further processing. If units are shown, dimensions will be exported with units.

# Printing

Only the groups of the Parts List that are not hidden will appear on the printed version. The report will always show the date and the units of the model (to avoid the [Spinal Tap - Stonehenge](https://www.youtube.com/watch?v=071cXxCNj5A) problem).

