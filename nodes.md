# Overview over all supported Nodes

The following table shows all TechPack supported nodes with item exchange and/or command interface.
  
Req:.......request/response messages the node supports  
Tx:..  ......commands the node sends to other nodes  
Rx:.. ......commands from other nodes, the node supports  
  
All commands, requests and responses are send as text strings.
  
  
  

| Node                  | Img                          | Command Interface                            | Description |
| --------------------- | ---------------------------- | -------------------------------------------- | ----------- |
| Tubelib Black Hole    | [[/images/black_hole.png]]   | Req: "state" >> number of disappeared items | pushed in items disappear|
| Tubelib Button/Switch | [[/images/button.png]]       | Tx: "on", "off" | |
| Tubelib Distributor   | [[/images/distributor.png]]  | Rx: "on", "off" <br> Rx: "filter" slot, val <br> Req: "state" >>  state| Tube support (push/pull)<br> States: "running", "stopped", "standby"<br> Slot: "red", "green", "blue", "yellow"<br>Val: "on", "off"|
| Tubelib Lamp          | [[/images/lamp.png]]         | Rx: "on", "off" |  |
| Tubelib Pusher        | [[/images/pusher.png]]       | Rx: "on", "off" <br> Req: "state" >>  state | States: "running", "stopped", "standby", "blocked" |
| default Chest         | [[/images/chest.png]]        | - | Tube support (push/pull) |
| default Locked Chest  | [[/images/chest.png]]        | - | Tube support (push/pull) |
| Tubelib Protected Chest  | [[/images/chest.png]]        | - | Tube support (push/pull) |
| default Furnace       | [[/images/furnace.png]]      | - | Tube support (push/pull), "burnable" items are used as fuel |
| Tubelib Autocrafter   | [[/images/autocrafter.png]]  | - | Tube support (push/pull) |
| Tubelib Fermenter     | [[/images/fermenter.png]]    | Rx: "on", "off" <br> Req: "state" >>  state | Tube support (push/pull)<br> States: "running", "stopped", "standby", "fault" |
| Tubelib Funnel        | [[/images/funnel.png]]       | - | Tube support (push/pull) |
| Tubelib Grinder       | [[/images/grinder.png]]      | Rx: "on", "off" <br> Req: "state" >>  state | Tube support (push/pull)<br> States: "running", "stopped", "standby", "fault" |
| Tubelib Harvester     | [[/images/harvester.png]]    | Rx: "on", "off" <br> Req: "state" >>  state <br> Req: "fuel" >> fuel state | Tube support (push/pull)<br> States: "running", "stopped", "standby", "fault" <br> Fuel states: "full", "loaded", "empty"  |
| Tubelib Fast Pusher   | [[/images/fast_pusher.png]]  | Rx: "on", "off" <br> Req: "state" >>  state | States: "running", "stopped", "standby", "blocked" |
| Tubelib Quarry        | [[/images/quarry.png]]       | Rx: "on", "off" <br> Req: "state" >>  state <br> Req: "fuel" >> fuel state | Tube support (push/pull)<br> States: "running", "stopped", "standby", "fault" <br> Fuel states: "full", "loaded", "empty"  |
| Tubelib Reformer      | [[/images/reformer.png]]     | Rx: "on", "off" <br> Req: "state" >>  state | Tube support (push/pull)<br> States: "running", "stopped", "standby", "fault" |
| Tubelib Access Lock   | [[/images/access_lock.png]]  | Tx: "on", "off" | |
| Tubelib Color Lamp    | [[/images/color_lamp.png]]   | Rx: "on", "off" | The color has to be selected by means of the node form |
| Tubelib Door Block    | [[/images/door.png]]         | Rx: "on", "off" | The texture has to be selected by means of the node form |
| Tubelib Gate Block    | [[/images/gate.png]]         | Rx: "on", "off" | The texture has to be selected by means of the node form |
| Tubelib Mesecons Converter | [[/images/mesecon_converter.png]] | Tx/Rx: "on", "off" | Converter between Mesecons and Tubelib commands with Programmer support |
| Tubelib Repeater      | [[/images/repeater.png]]     | Forwards all commands | With Programmer support |
| Tubelib Sequencer     | [[/images/sequencer.png]]    | Rx: "on", "off", Tx: "on", "off" | |
| Tubelib Timer         | [[/images/timer.png]]        | Tx: "on", "off" | |
| Automatic Gravel Sieve | [[/images/gravel_sieve.png]] | - | Tube support (push/pull) |
| SmartLine Button/Switch | [[/images/sl_button.png]]       | Tx: "on", "off" | |
| SmartLine Controller  | [[/images/controller.png]]   | Rx: "on", "off" <br> Req: "state" >>  state | States: "running", "stopped" |
| SmartLine Display     | [[/images/display.png]]      | Rx: "text", "row", "clear" | see SmartLine Controller documentation |
| SmartLine Player Detector | [[/images/detector.png]] | Tx: "on", "off" | With Programmer support |
| SmartLine Repeater    | [[/images/sl_repeater.png]]  | Forwards all commands | With Programmer support |
| SmartLine Sequencer   | [[/images/sl_sequencer.png]] | Rx: "on", "off", Tx: "on", "off" | |
| SmartLine Signal Tower | [[/images/signal_tower.png]] | Rx: "green", "amber", "red", "off" <br> Req: "state" >>  state | States: "green", "amber", "red", "off" |
| SmartLine Timer       | [[/images/sl_timer.png]]     | Tx: "on", "off" | |
| SaferLua Controller   | [[/images/lua_controller.png]] |  Req: "state" >>  state | States: "running", "stopped" |
| SaferLua Server       | [[/images/server.png]]         |  | for commands see [here](SL-Controller-Commands#server-commands) |
| SaferLua Battery      | [[/images/battery.png]]        |  | Needed by the SaferLua Controller |

