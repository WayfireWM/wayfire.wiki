The goal of this document is to describe the various components in Wayfire's core and elaborate a bit on how they interact with each other.

**Note 1**: If you are not sure what a Wayland compositor is, make sure to first read [some of the tasks of a wayland compositor](https://github.com/WayfireWM/wayfire/wiki/%5BWIP%5D-What-does-a-compositor-do%3F) to better understand what all of the classes below are needed for.

**Note 2**: this isn't a full description of Wayfire's API. For details, refer to the corresponding header files and the doc strings for each method/field.

## High-level overview

Wayfire follows a mostly object-oriented design (but individual functions are also present where that makes sense). As a result, most of the logic is structured around the following main classes:

- The singleton class `wf::core_interface_t`. It is a composition of various other classes, which have responsibility for output management, input handling and other smaller functionalities.
- `wf::output_t` is a per-monitor object. It is again a composition of several inter-connected subobjects:
  - `render_manager_t` is the subobject responsible for all drawing operations and damage tracking.
  - `workspace_manager_t` is the subobject which keeps track of view stacking order and workspaces.
  - `plugin_loader` is the subobject which dynamically loads and unloads the plugins on each output.
- `wf::view_interface_t` is an abstraction for any window-like entity. Typically used to represent client windows together with their position, transforms, child views (dialogs), decorations and more.
- `wf::plugin_interface_t` is the base class for all plugins.


These objects form a hierarchy: Plugins and Views are part of an Output, Outputs are part of Core.

The following sections should provide a little more detail on each of these parts.

## Core

TODO 

## Output
TODO
### Render Manager
TODO
### Workspace Manager
TODO
### Plugin Loader
TODO
## Views
TODO
## Plugins
TODO