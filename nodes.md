# Overview over all supported Nodes

The following table shows all TechPack supported nodes with item exchange and the supported tubelib commands.  
Command description are below.
  
  
  

| Node                  | Img                          | Supported commands                           | Description |
| --------------------- | ---------------------------- | -------------------------------------------- | ----------- |
| Tubelib Black Hole    | [[/images/black_hole.png]]   | state >> number of disappeared items         | pushed in items disappear|
| Tubelib Button/Switch | [[/images/button.png]]       | control                                      |             |
| Tubelib Distributor   | [[/images/distributor.png]]  | control, state, counter, cl_count, filter    | Tube support (push)<br> States are: "running", "stopped", "standby", "blocked", "defect" |
| Tubelib Lamp          | [[/images/lamp.png]]         | control                                      |             |
| Tubelib Pusher        | [[/images/pusher.png]]       | control, state                               | States are: "running", "stopped", "standby", "blocked", "defect" |
| default Chest         | [[/images/chest.png]]        | -                                            | Tube support (push/pull) |
| default Locked Chest  | [[/images/chest.png]]        | -                                            | Tube support (push/pull) |
| Tubelib Protected Chest  | [[/images/tl_chest.png]]  | state, player_action                         | Tube support (push/pull)<br> States are: "empty", "loaded", "full" |
| default Furnace       | [[/images/furnace.png]]      | -                                            | Tube support (push/pull), "burnable" items are used as fuel |
| Tubelib Autocrafter   | [[/images/autocrafter.png]]  | control, state, counter, cl_count            | Tube support (push/pull) |
| Tubelib Fermenter     | [[/images/fermenter.png]]    | control, state                               | Tube support (push/pull)<br> States are: "running", "stopped", "standby", "fault", "blocked", "defect" |
| Tubelib Funnel        | [[/images/funnel.png]]       | state                                        | Tube support (push/pull)<br> States are: "empty", "loaded", "full" |
| Tubelib Grinder       | [[/images/grinder.png]]      | control, state                               | Tube support (push/pull)<br> States are: "running", "stopped", "standby", "fault", "blocked", "defect" |
| Tubelib Harvester     | [[/images/harvester.png]]    | control, state, fuel                         | Tube & HighPerf Pusher support (push/pull)<br> States are: "running", "stopped", "standby", "fault", "blocked", "defect" |
| Tubelib Fast Pusher   | [[/images/fast_pusher.png]]  | control, state                               | States are: "running", "stopped", "standby", "blocked" |
| Tubelib Quarry        | [[/images/quarry.png]]       | control, state, fuel                         | Tube support (push/pull)<br> States are: "running", "stopped", "standby", "fault", "blocked", "defect" |
| Tubelib Reformer      | [[/images/reformer.png]]     | control, state                               | Tube support (push/pull)<br> States are: "running", "stopped", "standby", "fault", "blocked", "defect" |
| Tubelib Detector      | [[/images/addons1_detector.png]]  | Tx: "on", "off"                         | Tube like node. Sends a command when items path through |
| Tubelib Teleporter    | [[/images/teleporter.png]]   | -                                            | Tube like node |
| Tubelib Access Lock   | [[/images/access_lock.png]]  | Tx: "on", "off"                              | |
| Tubelib Color Lamp    | [[/images/color_lamp.png]]   | control                                      | The color has to be selected by means of the node form |
| Tubelib Door Block    | [[/images/door.png]]         | control                                      | The texture has to be selected by means of the node form |
| Tubelib Gate Block    | [[/images/gate.png]]         | control                                      | The texture has to be selected by means of the node form |
| Tubelib Mesecons Converter | [[/images/mesecon_converter.png]] | Tx/Rx: "on", "off"                 | Converter between Mesecons and Tubelib commands with Programmer support |
| Tubelib Repeater      | [[/images/repeater.png]]     | Forwards all commands                        | With Programmer support |
| Tubelib Sequencer     | [[/images/sequencer.png]]    | control,<br> Tx: "on", "off"                 | |
| Tubelib Timer         | [[/images/timer.png]]        | Tx: "on", "off"                              | |
| Tubelib Liquid Sampler | [[/images/watersampler.png]] | control, state                              | Tube support (push/pull)<br> States are: "running", "stopped", "standby", "fault", "defect" |
| Automatic Gravel Sieve | [[/images/gravel_sieve.png]] | -                                           | Tube support (push/pull) |
| SmartLine Button/Switch | [[/images/sl_button.png]]  | Tx: "on", "off"                              | |
| SmartLine Controller  | [[/images/controller.png]]   | control, state,<br> Tx: all commands         | States are: "running", "stopped" |
| SmartLine Display     | [[/images/display.png]]      | display, cl_screen                           | see SmartLine Controller documentation |
| SmartLine Player Detector | [[/images/detector.png]] | Tx: "on", "off"                              | With Programmer support |
| SmartLine Repeater    | [[/images/sl_repeater.png]]  | Forwards all commands                        | With Programmer support |
| SmartLine Collector   | [[/images/sl_collector.png]]  | state, Tx: "on", "off"                      | Provided states are: "running", "stopped", "standby", "blocked", "fault", "defect".<br>With Programmer support. |
| SmartLine Sequencer   | [[/images/sl_sequencer.png]] | control,<br> Tx: "on", "off"                 | |
| SmartLine Signal Tower | [[/images/signal_tower.png]] | control, state                              | States/commands are: "green", "amber", "red", "off" |
| SmartLine Timer       | [[/images/sl_timer.png]]     | Tx: "on", "off"                              | |
| SaferLua Controller   | [[/images/lua_controller.png]] |  state                                     | States: "running", "stopped" |
| SaferLua Server       | [[/images/server.png]]         |  | for commands see [here](SL-Controller-Commands#server-commands) |
| SaferLua Battery      | [[/images/battery.png]]        |  | Needed by the SaferLua Controller |
| HighPerf Pusher       | [[/images/hp_pusher.png]]      | control, state                               | States are: "running", "stopped", "standby", "blocked", "defect" |
| HighPerf Chest        | [[/images/hp_chest.png]]     | state, player_action                         | Tube support (push/pull)<br> States are: "empty", "loaded", "full" |
| HighPerf Distributor  | [[/images/hp_distributor.png]]  | control, state, counter, cl_count, filter | Tube support (push)<br> States are: "running", "stopped", "standby", "blocked", "defect" |
| HighPerf Pushing Chest | [[/images/hp_pushing_chest.png]]  | state                                  | Tube support (push/pull)<br> States are: "empty", "loaded", "full", "blocked", "defect" |
| Warehouse Boxes       | [[/images/techpack_warehouse_copper.png]]  | state, num_items               | Tube support (push/pull)<br> States are: "running", "stopped", "standby", "blocked", "defect" |



## Commands Overview

| Command   | command payload | response                                           | Controller function               | Description         |
| ----------| --------------- | -------------------------------------------------- | --------------------------------- | ------------------- |
| control   | nil             | nil                                                | `$send_cmnd(num, text)`           | turn node on/off |
| state     | nil             | response is node specific (see above)              | `$get_status(num)`                | read node state |
| counter   | nil             | counter val or for Distributor something like <br>`{red=1, green=0, blue=8, yellow=0}` | `get_counter(num)` | request the item counter |
| cl_count  | nil           | nil                                                | `clear_counter(num)`              | set counter(s) to zero |
| fuel      | nil             | "full", "loaded", or "empty"                       | `$get_fuel_status(num)`           | read fuel state |
| filter    | {slot=slot, val=val} | nil                                           | `set_filter(num, slot, val)`      | enable/disable distributor slots |
| display   | {row = row, str = text} | nil                                        | `$display(num, row, text,...)`    | output text to the display |
| cl_screen | nil             | nil                                                | `$clear_screen(num)`              | clear the display |
| player_action | nil         | {player-name, action, item-name}                   | `$get_player_action(num)`         | actions are "take" and "put" |
| num_items | index           | number of stored items in the requested slot       | `$get_num_items(num, idx)`        | slot index = 1..8 |

