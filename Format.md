`vil` (Visual Intermediate Language) is a simple format to describe visual components of an application. It can be seen as `bytecode` or `il` for visual designs.

The main goal of `vil` is to define designs in an easily manipulable way for tools to process / convert them. `vil` is meant to be used in a typical `etl` process for designs.

`vil` is meant to be processed, so it exposes properties organized in a way that tools can easily process them. `vil` can be divided in 3 big categories of data: `elements`, `styles` and `layouts`.

## Elements

A design is typically made of shapes. Those shapes have common properties such as path and size. 

In `vil` they are called **elements**.

## Styles

A design also define styles to shapes, such as border, fills, text color, etc...

In `vil` styles are associated with an element.

## Layouts

A design organizes *shapes* in a tree where nodes are *layers* and leafs are *shapes*. Those *shapes* have position and transformations applied to them.

In `vil` a layout is simply a tree of elements. *Layers* are a special kind of elements called **containers**.