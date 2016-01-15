Welcome to the Splitscreen wiki!

Splitscreen allows you to easily setup multiple viewports that show the output of different cameras. 

# Setup

Cameras are identified by a property called **viewport** by value. The value can be String (e.g. "A", "B", "C") or numbers (e.g. 1, 2, 3). 

One object needs to perform the splitscreen setup. It needs a property called **layout** which contains the layout string (see section layout language). For example the layout "h(1,2)" creates a side-by-side splitscreen. The left viewport renders the image of the camera with **viewport** = 1 and the right viewport renders the image of the camera with **viewport** = 2.

The splitsetup executes controller **splitscreen.setup** to establish the viewports. 

# Layout language

You can describe the layout with a very simple layout language. There are two operations possible:

* v( viewport, viewport, ...) to layout the viewports vertical
* h( viewport, viewport, ...) to layout the viewports horizontal
* each viewport is either an operation (v, h) or matches the value of **viewport** at a camera

## Remarks
* The operations accept any number of parameters. 
* Each split will get the same dimensions. For example, you split into three viewports each viewport gets 1/3 of the the complete size. 
* The operations can be nested
* Nested operations operate on the current viewport, splitting it even more. 

## Examples:

side-by-side: **h(1,2)**

![h(1,2) layout image](https://raw.githubusercontent.com/BlenderMonster/Splitscreen/master/src/doc/images/horizontal.png)

one over the other: **v(a,b)**

![v(1,2) layout image](https://raw.githubusercontent.com/BlenderMonster/Splitscreen/master/src/doc/images/vertical.png)

mayor top and side-by-side below: **v(h(2,3), 1)**

![v(h(2,3), 1) layout image](https://raw.githubusercontent.com/BlenderMonster/Splitscreen/master/src/doc/images/vertical%20with%20horizontal.png)
