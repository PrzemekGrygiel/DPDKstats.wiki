### Command example
`vif --get 22 core 10 --rate`
![](https://github.com/PrzemekGrygiel/DPDKstats/blob/master/pictures/vif_get.png)

### Description
**`RX device`** - counter of received packages by physical interface (NIC card), used only for vif 0/0

**`RX port`** - counter of received packages by logical port 

**`RX queue`** - counter of pulled packages by PMD in a queue (pulling core)

**`RX queue errors`** - error counter of lcores, physical cores used for packages pulling starting from position 10

**`RX packets`** - counter of received packages by "processing" core

**`TX device`** - counter of sent packages by physical interface (NIC card), used only for vif 0/0

**`TX port`** - counter of sent packages by logical port 

**`TX queue`** - TBD

**`TX packets`** - counter of sent packages by "processing" core

**`Drops`** - counter of drops, to get more info run command with option `--get-drop-stats`