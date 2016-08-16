`vil` (Visual Intermediate Language) is a simple format to describe visual components of an application. It can be seen as `bytecode` or `il` for visual designs.

The main goal of `vil` is to define designs in an easily manipulable way for tools to process / convert them. `vil` is meant to be used in a typical `etl` process for designs.

`vil` is meant to be processed, so it exposes properties organized in a way that tools can easily process them. `vil` can be divided in 3 big categories of data: `elements`, `styles` and `layouts`.

## Elements

A design is typically made of shapes. Those shapes have common properties such as path and size. 

In `vil` they are called **elements** with the following properties:

| Name     | Description                                        |
| :------- | :------------------------------------------------- |
| `x`      | The `x` coordinate in `px` of the element.         |
| `y`      | The `y` coordinate in `px` of the element.         |
| `width`  | The width in `px` of the element.                  |
| `height` | The height in `px` of the element.                 |
| `path`   | An array of points or a `svg` path of the element. |

## Styles

A design also define styles to shapes, such as border, fills, text color, etc...

In `vil` styles are properties for an elements:

| Name      | Description                                  |
| :-------- | :------------------------------------------- |
| `borders` | An array of borders or `css` borders.        |
| `fills`   | An array of background or `css` backgrounds. |

## Layouts

A design organizes *shapes* in a tree where nodes are *layers* and leafs are *shapes*. Those *shapes* have position and transformations applied to them.

In `vil` a layout is simply a tree of elements. *Layers* are a special kind of elements called **containers**.

## Composition

## Hoisting

On of the main goal of `vil` is to be able to `dedup` **elements**, **styles** and **layouts** for further processing as code generation or conversion for example.

`vil` uses **hoisting** for that. Hoisting regroup common properties higher in the layout tree and **reference** them. Those groups of properties are called **symbols**.

Let's take the following example:

```yaml
layout:
  children:
    - name: post
      type: rect
      x: 0
      y: 0
      width: 300
      height: 300
      background: blue
    - name: post
      type: rect
      x: 300
      y: 0
      width: 300
      height: 300
      background: white
    - name: post
      type: rect
      x: 600
      y: 0
      width: 300
      height: 300
      background: red
```

Hoisting creates a special property **symbols** that regroup common properties. **Symbols** are elements that can be referenced elsewhere down in the tree:

```yaml
posts:
  symbols:
    post:
      type: rect
      y: 0
      width: 300
      height: 300
  children:
    - type: .post
      x: 0
      background: blue
    - type: .post
      x: 300
      background: white
    - type: .post
      x: 600
      background: red
```

### Variants

Hoisting can also create **symbols variants** which allow to hoist properties with different values and create variants of the symbols:

```yaml
posts:
  symbols:
    post:
      y: 0
      width: 300
      height: 300
      variants:
        blue:
          background: blue
        white:
          background: white
        red:
          background: red
  children:
    - type: .post.blue
      x: 0
    - type: .post.white
      x: 300
    - type: .post.red
      x: 600
```

### Eligible properties

Hoisting can happen for a group of eligible properties that the user specifies. Other properties are then discarded.

### Values

Hoisting can happen on values too. In this case, a property is created with the plural type name of the value, which is then referenced.

```yaml
layout:
  colors:
    blue: blue
    white: white
    red: red
  children:
    - id: post
      x: 0
      y: 0
      width: 300
      height: 300
      background: ${colors.blue}
    - id: post
      x: 300
      y: 0
      width: 300
      height: 300
      background: ${colors.white}
    - id: post
      x: 600
      y: 0
      width: 300
      height: 300
      background: ${colors.red}
```

### Scopes

Scopes can be defined in order to limit hoisting to a given *element*.

## Flattening

`vil` allows to flatten a hierarchy of elements into one. It can be useful for `svg`s or to merge several elements into one.

## Containment detection

Sometimes elements are visually contained in a parent element, but it's not reflected in the hierarchy. **Containment detection** allows to shake the tree to visual containment is reflected into the hierarchy.

## Positioning

By default all elements are positioned absolutely to the root element. Positioning can be altered in 2 ways: **relative positioning** and **flow positioning**.

Relative positioning simply translates the coordinates of a group of elements relatively to their parent's coordinates.

Flow positioning Tries to remove completely **x** and **y** coordinates and mimic the browser. If **fluid** is specified, the **width** will be expressed in percentage of the container's width.