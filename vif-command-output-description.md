### Command example
`vif --get 22 core 10 --rate`
![](https://github.com/PrzemekGrygiel/DPDKstats/blob/master/pictures/vif_get.png)

### Description
**`RX device`** - counter of received packages by physical interface (NIC card), used only for vif 0/0. Warning! counters  are from vif 0/0 not from physical NIC.

**`RX port`** - counter of received packages by logical port 

**`RX queue`** - counter of inter core communication queues usege

**`RX queue errors`** - error counter of lcores queues usage, physical cores used for packages pulling starting from position 10

**`RX packets`** - counter of received packages by "processing" core

**`TX device`** - counter of sent packages by physical interface (NIC card), used only for vif 0/0. Warning! counters  are from vif 0/0 not from physical NIC.

**`TX port`** - counter of sent packages by logical port 

**`TX queue`** - counter of inter core communication queues usege

**`TX queue errors`** - error counter of lcores queues usage, physical cores used for packages pulling starting from position 10

**`TX packets`** - counter of sent packages by "processing" core

**`Drops`** - counter of drops, to get more info run command with option `--get-drop-stats`

## Packet flow from a NIC to a VM
![](https://github.com/PrzemekGrygiel/DPDKstats/blob/master/pictures/nic_to_vm.png)

## Packet flow from a VM to a NIC
![](https://github.com/PrzemekGrygiel/DPDKstats/blob/master/pictures/vm_to_nic.png)