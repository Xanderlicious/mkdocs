![Unifi Dream Machine SE](images/udm-se.png)

### Unifi Dream Machine Pro SE (UDM-SE)

I have upgraded my network again, and the UDM Pro SE has replaced the [Unifi Cloud Gateway Ultra](Unifi%20Cloud%20Gateway%20Ultra.md).  Ubiquiti now sell it as the Dream Machine SE.

It is a 1U rack-mount gateway which acts as the router and firewall, and runs the UniFi Network controller itself, so there is still no need to host a separate controller.  It manages the `10.36.100.0/24` LAN subnet.

### Specs

| Component | Detail |
| --- | --- |
| CPU | Quad-core ARM Cortex-A57 @ 1.7 GHz |
| Memory | 4 GB |
| Storage | 128 GB integrated SSD, plus a 3.5" HDD bay for NVR recording |
| LAN ports | 8 x 1GbE RJ45 with PoE (180W total budget) |
| Other ports | 1 x 2.5GbE RJ45 and 2 x 10G SFP+ |
| IDS/IPS throughput | 3.5 Gbps |
| Display | 1.3" touchscreen |
| UniFi applications | Network, Protect, Access, Talk, Connect |

Figures are from Ubiquiti's [tech specs](https://techspecs.ui.com/unifi/cloud-gateways/udm-se).

### Dynamic File

I still use a Traefik dynamic file so that I can connect to the Network Controller using my domain and SSL.

This Dynamic File can be found [here](https://docs.xmsystems.co.uk/dynamic/#unifi-ucg)
