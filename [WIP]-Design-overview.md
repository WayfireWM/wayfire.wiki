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

This is the first object that gets created in Wayfire. It is usually accessed via `wf::get_core()` which returns the single instance of this class.

#### Public API
- `output_layout` is the pointer to the output layout manager. This object is responsible for managing the current configuration of outputs (their mode, position, scale, mirroring, DPMS, etc.), as well as for creating and destroying outputs when they are plugged and unplugged by the wlroots backend. It also is responsible for creating and destroying virtual outputs in case that no physical outputs are present.

- `config` is the object where all of Wayfire's configuration is stored. This is the glue code between plugins (which directly consume options via `wf::option_wrapper`) and the configuration backend, which is responsible for populating the config manager with options and for updating it at runtime.

- `protocols` contains objects to all wlroots-enabled protocols that core creates.

- Methods for controlling the focused layer (used by lockscreens & similar)

- Methods for focusing a particular output

- Registering a view via `add_view`

- Methods which are wrappers around seat and input related functionality - touch gestures, manipulating the cursor and keyboard focus.

#### Private members

The core implementation (not public API, accessible by `wf::get_core_impl()`) has a few further important members:

- `input` is the object which contains input state like: currently active input grab, exclusive clients like lockscreens which disable input to other clients, active input devices.

- `seat` represents a group of input devices which logically belong together. Each seat has a cursor and keyboard focus (which get the corresponding input events), has its own cursor image and position, and also supports primary selection, clipboard and drag-and-drop.

Note: While some wlroots compositors support multiple seats, Wayfire's design currently does not allow more than one.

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