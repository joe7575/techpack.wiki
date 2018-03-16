# Overview over all supported Nodes

The following table shows all TechPack supported nodes with item exchange and/or command interface.
  
Req:.......request/response messages the node supports  
Tx:..  ......commands the node sends to other nodes  
Rx:.. ......commands from other nodes, the node supports  
  
  
  

| Node                  | Img                          | Command Interface                            | Description |
| --------------------- | ---------------------------- | -------------------------------------------- | ----------- |
| Tubelib Black Hole    | [[/images/black_hole.png]]   | Req: "state" >> number of disappeared items | pushed in items disappear|
| Tubelib Button/Switch | [[/images/button.png]]       | Tx: "on", "off" | |
| Tubelib Distributor   | [[/images/distributor.png]]  | Rx: "on", "off" <br> Req: "state" >>  state | Tube support (push/pull)<br> States: "running", "stopped", "standby"|
| Tubelib Lamp          | [[/images/lamp.png]]         | Rx: "on", "off" |  |
| Tubelib Pusher        | [[/images/pusher.png]]       | Rx: "on", "off" <br> Req: "state" >>  state | States: "running", "stopped", "standby", "blocked" |
| default Chest         | [[/images/chest.png]]        | - | Tube support (push/pull) |
| default Locked Chest  | [[/images/chest.png]]        | - | Tube support (push/pull) |
| default Furnace       | [[/images/furnace.png]]      | - | Tube support (push/pull), "burnable" items are used as fuel |
| Tubelib Autocrafter   | [[/images/autocrafter.png]]  | - | Tube support (push/pull) |
| Tubelib Fermenter     | [[/images/fermenter.png]]    | Rx: "on", "off" <br> Req: "state" >>  state | Tube support (push/pull)<br> States: "running", "stopped", "standby", "blocked" |
| Tubelib Funnel        | [[/images/funnel.png]]       | - | Tube support (push/pull) |
| Tubelib Grinder       | [[/images/grinder.png]]      | Rx: "on", "off" <br> Req: "state" >>  state | Tube support (push/pull)<br> States: "running", "stopped", "standby", "blocked" |
| Tubelib Harvester     | [[/images/harvester.png]]    | Rx: "on", "off" <br> Req: "state" >>  state <br> Req: "fuel" >> fuel state | Tube support (push/pull)<br> States: "running", "stopped", "standby", "blocked" <br> Fuel states: full", "loaded", "empty"  |



