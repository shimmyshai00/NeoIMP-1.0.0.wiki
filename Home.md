Welcome to the NeoIMP wiki!

# What is NeoIMP?

NeoIMP (Neo Image Manipulation Program) is meant to be a starting-off point to build a hopefully easier-to-maintain, for the programmer, _and_ easier to use, for the user, Photoshop analogue and alternative to the GNU Image Manipulation Program (GIMP). It was inspired by its author's frustration with that program and its codebase, and with the lament that even now, GNU/Linux lacks an open-code 2D image editing analogue that is on the level of what Blender is for 3D.

In particular, for the programmer it aims to be more friendly at attracting new developers: instead of writing it in C with GObject, which is a bit of a clunky setup to use, it is written in C++, and moreover uses more modern architectural principles in organizing its code such as the MVC pattern and multi-tier architecture.

For the user, the ideal will be to have a user interface that is reasonably and logically organized and intuitive. And in terms of functionality, it aims to at least in the first "proper" version be at an equivalent level to some of the earlier versions of Photoshop. But right now, we're just trying to build a simple stub, to see if this is even a viable or sensible project, that can view, load, and save images and perform a few simple edits involving selections and layers, i.e. far from a complete raster image editor. This programmer (Shimmy Shai) is doing this also because it's a fun and cool thing to make, even if it ultimately does not go anywhere beyond a stub state.