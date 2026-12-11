# Architecture et adressage

## Topologie

| Extrémité A | Extrémité B | Usage |
|---|---|---|
| R-HQ G0/0 | SW-HQ-D G0/1 | Trunk 802.1Q |
| R-HQ S0/0/0 | R-EST S0/0/0 | PPP CHAP |
| R-HQ S0/0/1 | R-OUEST S0/0/0 | PPP CHAP |
| SW-HQ-D F0/1-2 | SW-HQ-A F0/23-24 | LACP Po1 |
| SW-HQ-D F0/3-4 | SW-HQ-B F0/23-24 | LACP Po2 |
| SW-HQ-A F0/22 | SW-HQ-B F0/22 | Trunk de secours |
| R-EST G0/0 | SW-EST G0/1 | Trunk 802.1Q |
| R-OUEST G0/0 | SW-OUEST G0/1 | Trunk 802.1Q |

## Ports d'accès

| Switch | Ports | VLAN |
|---|---|---|
| SW-HQ-D | F0/5 | 30 - DHCP/DNS |
| SW-HQ-D | F0/6 | 30 - INTRA |
| SW-HQ-D | F0/7 | 50 - Finance |
| SW-HQ-D | F0/8 | 60 - Portail |
| SW-HQ-A | F0/1-2 | 10 - Clients HQ |
| SW-HQ-A | F0/3 | 99 - Gestion HQ |
| SW-HQ-B | F0/1-2 | 20 - Finance |
| SW-HQ-B | F0/3 | 40 - Invités |
| SW-EST | F0/1-2 | 110 - Clients |
| SW-EST | F0/3 | 140 - Invités |
| SW-EST | F0/4 | 199 - Gestion |
| SW-OUEST | F0/1-2 | 210 - Clients |
| SW-OUEST | F0/3 | 240 - Invités |
| SW-OUEST | F0/4 | 299 - Gestion |

## VLAN

| VLAN | Zone | Réseau | Passerelle |
|---:|---|---|---|
| 10 | HQ Clients | 10.10.10.0/24 | 10.10.10.1 |
| 20 | HQ Finance | 10.10.20.0/24 | 10.10.20.1 |
| 30 | Serveurs | 10.10.30.0/24 | 10.10.30.1 |
| 40 | HQ Invités | 10.10.40.0/24 | 10.10.40.1 |
| 50 | Serveurs Finance | 10.10.50.0/24 | 10.10.50.1 |
| 60 | Portail invité | 10.10.60.0/24 | 10.10.60.1 |
| 99 | Gestion HQ | 10.10.99.0/24 | 10.10.99.1 |
| 110 | EST Clients | 10.20.10.0/24 | 10.20.10.1 |
| 140 | EST Invités | 10.20.40.0/24 | 10.20.40.1 |
| 199 | EST Gestion | 10.20.99.0/24 | 10.20.99.1 |
| 210 | OUEST Clients | 10.30.10.0/24 | 10.30.10.1 |
| 240 | OUEST Invités | 10.30.40.0/24 | 10.30.40.1 |
| 299 | OUEST Gestion | 10.30.99.0/24 | 10.30.99.1 |
| 998 | VLAN natif | Aucun | Aucun |
| 999 | VLAN parking | Aucun | Aucun |

## Adressage fixe

| Équipement | Adresse | Passerelle |
|---|---|---|
| SRV-DHCP-DNS | 10.10.30.10 | 10.10.30.1 |
| SRV-INTRA | 10.10.30.20 | 10.10.30.1 |
| SRV-FIN | 10.10.50.10 | 10.10.50.1 |
| SRV-PORTAIL | 10.10.60.10 | 10.10.60.1 |
| SW-HQ-D | 10.10.99.2 | 10.10.99.1 |
| SW-HQ-A | 10.10.99.3 | 10.10.99.1 |
| SW-HQ-B | 10.10.99.4 | 10.10.99.1 |
| SW-EST | 10.20.99.2 | 10.20.99.1 |
| SW-OUEST | 10.30.99.2 | 10.30.99.1 |
| PC-HQ-IT | 10.10.99.10 | 10.10.99.1 |
| PC-E-IT | 10.20.99.10 | 10.20.99.1 |
| PC-O-IT | 10.30.99.10 | 10.30.99.1 |

Tous les postes fixes utilisent `10.10.30.10` comme DNS.

## WAN

| Liaison | Réseau | Adresses |
|---|---|---|
| HQ-EST | 10.255.0.0/30 | HQ .1, EST .2 |
| HQ-OUEST | 10.255.0.4/30 | HQ .5, OUEST .6 |

Le routage OSPF est utilisé en area 0. Les interfaces passives sont activées par défaut, puis les deux interfaces série sont réactivées.
