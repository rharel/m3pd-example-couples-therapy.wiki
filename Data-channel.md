__Data channels__ are containers of [[packets|Data packet]] and are part of the [[CMS|Communication management system]]. Each channel may only carry packets with a specified payload type. A particular CMS instance allows immutable access to its supported channels.

| __Vitals__     |                  |
|:---------------|------------------|
| Component      | [[Communication management system]] |
| Reference page | [Communication.Management.ImmutableChannelBatch](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/interfacerharel_1_1_m3_p_d_1_1_communication_1_1_management_1_1_immutable_channel_batch.html) | 

## Usage
Access all supported channels through the `Channels` property of a CMS instance:
```cs
CommunicationManager cms = ...
foreach (var packet in cms.Channels.GetPackets<X>())
{
   // ...inspect packets on the channel carrying data of type 'X'.
}
```
