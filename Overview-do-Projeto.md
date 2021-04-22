The idea of ​​the project is to configure Non3GPP access to the 5G core of my5G (my5g.github.io). Access will be done through direct communication using LAN or WLAN in a real environment.

![Project overview](https://raw.githubusercontent.com/agenteph/my5Gc-non3gpp-Case/main/docs/modelo.png)

A 5G access network with a 5G core is standardized by 3GPP, that is, a UE reliably connects directly to the 5G core network. Although there are non-3GPP access networks that a mobile operator does not trust any access point to which the device's equipment can be connected via a Wireless Local Area Network (WLAN) or an IoT network (sensors and devices industry or rural property). The UE channels all traffic to a gateway on the network, which is trusted by a mobile operator using a Non-3GPP (Interworking function - N3IWF) function.

This is the non-3GPP access standardized in Release 15 for 5G. For a better understanding, the figure above shows a connection connection between the EU and an N3IWF function (which connects to the 5G core) and which in turn is connected to the real internet (wan).