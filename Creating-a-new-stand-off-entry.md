Once you have [opened) one or more XML files](Adding-XML-files and have [set up your stand-off elements](Setting-stand-off-elements), you can start creating stand-off entries. As you select elements, the entry will appear in the [current entry panel](#).

## Simple entry

Click on `@xml:id` attributes to add the id to the entry. The reference will be added to the current entry based on the set [behavior](Setting-stand-off-elements#overview).

![Simple entry example](https://raw.githubusercontent.com/raffazizzi/coreBuilder/gh-pages/images/wiki/simpleentry.png)

## XPointer entries

Click on the `XPointer` button on the top right of a XML file viewer. This will allow you to create an XPointer expression by selecting text. The XPointer implemented is defined in the [TEI Guidelines](http://www.tei-c.org/release/doc/tei-p5-doc/en/html/SA.html#SATS). The code that computes the selection is adapted from [@hcayless](https://github.com/hcayless/)'s [tei-xpointer.js](https://github.com/hcayless/tei-xpointer.js).

A selection needs to span from a text node to another text node. If the expression can be generated, you'll be prompted to add it to the current entry.
![Confirm XPointer example](https://raw.githubusercontent.com/raffazizzi/coreBuilder/gh-pages/images/wiki/xpointerconfirm.png)

## "Empty" entries

## Current entry panel overview

## Grouping elements