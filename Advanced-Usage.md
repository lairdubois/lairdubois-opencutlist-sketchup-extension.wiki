# Advanced Usage

To ensure the most meaningful results, a number of assumptions have been made while developing this extension. It is essential to follow these guidelines:

* Use **components** for modeling your project (scaled components are also supported). Only components will appear in the **Parts List**, although they may be nested in groups and even in components.
* Label the **definition** and the **instance** of your components, this information will appear in the Parts List.
* Correctly define the **component axes** to match the grain direction and/or the orientation of the piece in the raw material. Usually length/width or thickness cannot be swapped in wood.
* Apply Sketchup material to your components and configure its parameters through the plugin tab **Materials**.

The following screenshot shows how the red (length), green (width) and blue (thickness) axes are aligned to the drawer front of a nightstand. In this case, we want it to be made from solid oak with the grain running horizontally. To convey this intention, we set the local axes accordingly.

<img src="https://github.com/mobilarte/lairdubois-opencutlist-sketchup-extension/blob/wiki-docs/docs/img/img_2.png" alt="Local Axes" width="650">

Each drawer front is an instance of the same component (__front_top__), but with a different instance label (__upper__ and __lower__).

There are **2 drawers** per nightstand, but in this case you may have noticed that Sketchup lists **4 Solid Components**. This is because this particular model contains a hidden copy of the entire nightstand. The extension however will only list the **visible parts** of the nightstand in the **current scene**.

<img src="https://github.com/mobilarte/lairdubois-opencutlist-sketchup-extension/blob/wiki-docs/docs/img/img_3.png" alt="Components" width="650">

When selecting only the drawer fronts, we get the following **Parts List**.

<img src="https://github.com/mobilarte/lairdubois-opencutlist-sketchup-extension/blob/wiki-docs/docs/img/img_4.png" alt="Parts List" width="650">

If your model units are not metric, the area and volume will be replaced by **sq ft** and **board ft**.