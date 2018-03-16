# Overview over all supported Nodes

The following table shows all TechPack supported nodes with item exchange and/or command interface.
  
Req:.......request/response messages the node supports  
Tx:........commands the node sends to other nodes  
Rx:........commands from other nodes, the node supports  
  

| Node                  | Img                          | Command Interface                            | Description |
| --------------------- | ---------------------------- | -------------------------------------------- | ----------- |
| Tubelib Black Hole    | [[/images/black_hole.png]]   | Req: "state" >> number of disappeared items | pushed in items disappear |
| Tubelib Button/Switch | [[/images/button.png]]       | Tx: "on", "off" | |
| Tubelib Distributor   | [[/images/distributor.png]]  | RX: "on", "off" <br> Req: "state" >>  state | States: "running", "stopped", "standby" |
| Tubelib Lamp          | [[/images/lamp.png]]         | RX: "on", "off" |  |