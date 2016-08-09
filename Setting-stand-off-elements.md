By default, coreBuilder creates entries using `tei:linkGrp`, `tei:link`, and lists selected ids in `tei:link`'s `@target` attribute. You can set other elements and behaviors by clicking on "Stand-off" on the sidebar.

## Overview

The panel allows you to set up to four elements, the ones in bold are required:

* _**Wrapper**_: the element that will contain a full entry;
* _Grouping element_: an element that can group container elements (see [grouping](Creating-a-new-stand-off-entry#grouping-elements));
* _Container_: the element that will wrap and contain pointer elements;
* _**Pointer element**_: the element that will contain the actual reference to the XML data.

![Example of setting elements pane](https://raw.githubusercontent.com/raffazizzi/coreBuilder/gh-pages/images/wiki/settingels.png)

You can also determine how new pointers can be added. Currently there are three options:

* _Attribute_: new references are added to the pointer element's attribute <br/>
  (e.g. `<link target="#ID1 #ID2"/>`)
* _New element_: a new pointer element is created with every new reference <br/>
  (e.g. `<link target="#ID1"/> <link target="#ID2"/>`)
* _New container for new files_: a container is created for every referenced file <br/>
  (e.g. `<rdg> <ptr target="F1#ID1"/></rdg> <rdg><ptr target="F2#ID1"/></rdg>`)

If you have a suggestion for other behaviors, please open an issue.

*Elements and behaviors can be changed at any point and different entries can have different settings.*

## Adding or removing elements

You can turn on or off elements by clicking on the pen or cross icon respectively. Please note that the _grouping element_ is only available with certain behaviors.

![Example of activating or removing elements](https://raw.githubusercontent.com/raffazizzi/coreBuilder/gh-pages/images/wiki/addremoveel.png)

## Adding custom attributes

You can add attributes to the elements. This is useful if you expect certain elements to have specific attributes that you don't want to add at a later stage. Click on the `@` button to add a new attribute.

![Example of adding new attribute](https://raw.githubusercontent.com/raffazizzi/coreBuilder/gh-pages/images/wiki/newatt.png)

The shorthand `%filename` is available for adding the filename as part of an attribute value. If you have suggestions for more shorthands, please submit an issue.

![Example of attribute shorthand](https://raw.githubusercontent.com/raffazizzi/coreBuilder/gh-pages/images/wiki/attshorthand.png)

## Preset elements

You can choose from a list of preset elements. If you'd like to see a new preset group of elements, please request it with an issue.

![Example of element presets](https://raw.githubusercontent.com/raffazizzi/coreBuilder/gh-pages/images/wiki/presets.png)

