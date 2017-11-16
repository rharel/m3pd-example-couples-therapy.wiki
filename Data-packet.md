A __data packet__ bundles some data together with an identifier of the agent that produced it. Packets reside on [[data channels|Data channel]] of the [[CMS|Communication management system]].

| __Vitals__     |                  |
|:---------------|------------------|
| Component      | [[Communication management system]] |
| Reference page | [Communication.Packets.DataPacket](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/interfacerharel_1_1_m3_p_d_1_1_communication_1_1_packets_1_1_data_packet.html) | 

## Usage
Packets should not need to be created directly. They are made implicitly whenever an agent [[submits data|Communication-management-system#submitting-data]] to the CMS. Packets are also accessible through the CMS during the [[perception stage|Communication-management-system#perceiving-data]] of a CMS update iteration. 