# CDP and LLDP
[14-05+CDP+and+LLDP.pdf](https://github.com/user-attachments/files/19826814/14-05%2BCDP%2Band%2BLLDP.pdf)

Cisco Discovery Protocol (CDP) is a Cisco Propiretary Layer 2 protocol

It is used to share information with other directly connected Cisco equipment, such as the operating system version and IP.

This aids in troubleshooting by allowing administrators to map out how Cisco devices are connected to each other.

It is enabled by default on most cisco equipment.

It works at Layetr 2 so it is not nesessary for the device to have an IP address.

## CDP Commands

Switch (Config) # cdp run
Switch (config) # no cdp run
Switch (config-if)# no cdp enable
Switch# show cdp
Switch# show cdp neighbors
Switch# show cdp neighbors detail

# LLDP Link layer Discovery Protocol

LLDP is an open standard protocol which provides similar information to CDP

Differnces:

Depending on the switch and version it may be disabled by default
It is only supported on Physicial interfaces
It can only discover up to one device per port
it can discover Linux servers

## LLDP commands

Switch (config)# lldp run
Switch (config)# no lldp run
Switch (config-if)# no lldp transmit
Switch (config-if)# no lldp receive
Switch# show lldp
Switch# show lldp neighbors
Switch# show lldp neighbors detail




