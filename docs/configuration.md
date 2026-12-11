# Configuration et durcissement

Les lots doivent être réalisés dans l'ordre ci-dessous. Sauvegarder une copie du fichier Packet Tracer après chaque lot.

## Lot A - Construction et segmentation

1. Éteindre les routeurs avant d'ajouter les modules `HWIC-2T`.
2. Câbler la topologie conformément à [architecture.md](architecture.md).
3. Nommer les équipements et décrire les liens.
4. Créer les VLAN sur tous les switches.
5. Configurer les trunks en 802.1Q avec le VLAN natif `998`.
6. Limiter les VLAN autorisés sur chaque trunk.
7. Configurer les agrégats LACP `Po1` et `Po2`.
8. Activer Rapid-PVST.
9. Créer les sous-interfaces du routeur HQ et des deux agences.
10. Configurer les adresses IP et les `ip helper-address` vers `10.10.30.10`.

Commandes de contrôle :

```text
show vlan brief
show interfaces trunk
show etherchannel summary
show spanning-tree
show ip interface brief
```

## Lot B - WAN, PPP CHAP et OSPF

- R-HQ utilise `10.255.0.1/30` vers EST et `10.255.0.5/30` vers OUEST.
- R-EST utilise `10.255.0.2/30`.
- R-OUEST utilise `10.255.0.6/30`.
- PPP CHAP utilise les noms des routeurs comme identités.
- Chaque liaison possède un secret CHAP distinct.
- OSPF utilise le processus 1, les routeurs id `1.1.1.1`, `2.2.2.2` et `3.3.3.3`.

Exemple de configuration R-HQ :

```cisco
username R-EST password <CHAP_EST>
username R-OUEST password <CHAP_OUEST>

interface s0/0/0
 ip address 10.255.0.1 255.255.255.252
 clock rate 128000
 encapsulation ppp
 ppp authentication chap
 no shutdown

interface s0/0/1
 ip address 10.255.0.5 255.255.255.252
 clock rate 128000
 encapsulation ppp
 ppp authentication chap
 no shutdown

router ospf 1
 router-id 1.1.1.1
 passive-interface default
 no passive-interface s0/0/0
 no passive-interface s0/0/1
 network 10.10.0.0 0.0.255.255 area 0
 network 10.255.0.0 0.0.0.3 area 0
 network 10.255.0.4 0.0.0.3 area 0
```

Commandes de contrôle :

```text
show interfaces serial
show controllers serial
show ip ospf neighbor
show ip route
tracert
debug ppp authentication
undebug all
```

## Lot C - Durcissement administratif

Appliquer sur les huit équipements : trois routeurs et cinq switches.

```cisco
no ip domain-lookup
service password-encryption
enable secret <ENABLE>
username admin privilege 15 secret <MDP_ADMIN>
username support privilege 1 secret <MDP_SUPPORT>

banner motd # Acces reserve au personnel autorise NEXORA #

ip domain-name nexora.test
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
ip ssh time-out 60
ip ssh authentication-retries 3

line console 0
 login local
 exec-timeout 5 0
 logging synchronous

line vty 0 15
 login local
 transport input ssh
 exec-timeout 5 0
```

Configurer les adresses de gestion des switches :

```cisco
interface vlan 99
 ip address <ADRESSE_MGMT> 255.255.255.0
 no shutdown
ip default-gateway <PASSERELLE_MGMT>
```

- HQ : VLAN 99.
- EST : VLAN 199.
- OUEST : VLAN 299.

Créer une liste standard `SSH-ADMIN` limitant l'accès VTY aux PC d'administration autorisés. Appliquer `access-class SSH-ADMIN in` aux lignes VTY.

Ports inutilisés :

| Switch | Plage |
|---|---|
| SW-HQ-D | F0/9-24, G0/2 |
| SW-HQ-A/B | F0/4-21, G0/1-2 |
| SW-EST/OUEST | F0/5-24, G0/2 |

```cisco
interface range <PLAGE>
 switchport mode access
 switchport access vlan 999
 switchport nonegotiate
 shutdown
```

Terminer par `copy running-config startup-config`.

## Lot D - Sécurité des ports et STP

Appliquer Port Security aux ports permanents :

```cisco
interface range <PORTS>
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
 spanning-tree bpduguard enable
```

- Règle principale : violation `shutdown`.
- Sur `SW-HQ-A F0/2`, utiliser `restrict` pour comparer le rejet avec un port qui reste actif.
- Sauvegarder les adresses MAC sticky après un trafic légitime.
- Les ports `F0/18-19` sont réservés aux tests.

Commandes de contrôle :

```text
show port-security interface <interface>
show port-security
show spanning-tree
show interfaces status
```

## Lot E - DHCP sécurisé

Créer sur `SRV-DHCP-DNS` sept pools DHCP avec la passerelle correspondante, 100 adresses maximum, une plage débutant en `.100` et le DNS `10.10.30.10`.

| Pool | Début | Passerelle |
|---|---|---|
| P10 | 10.10.10.100 | 10.10.10.1 |
| P20 | 10.10.20.100 | 10.10.20.1 |
| P40 | 10.10.40.100 | 10.10.40.1 |
| P110 | 10.20.10.100 | 10.20.10.1 |
| P140 | 10.20.40.100 | 10.20.40.1 |
| P210 | 10.30.10.100 | 10.30.10.1 |
| P240 | 10.30.40.100 | 10.30.40.1 |

Créer les enregistrements DNS de type A :

| Nom | Adresse |
|---|---|
| intranet.nexora.test | 10.10.30.20 |
| finance.nexora.test | 10.10.50.10 |
| invite.nexora.test | 10.10.60.10 |

Activer HTTP et HTTPS sur les trois serveurs web.

Configurer DHCP Snooping sur chaque switch distribuant un VLAN client :

```cisco
ip dhcp snooping
ip dhcp snooping vlan <VLAN_CLIENTS>
no ip dhcp snooping information option
interface <UPLINK_OU_PORT_CHANNEL>
 ip dhcp snooping trust
interface range <PORTS_CLIENTS>
 ip dhcp snooping limit rate 10
```

Ne jamais définir les ports clients comme `trusted`.

## Lot F - ACL

Appliquer les ACL étendues en entrée des sous-interfaces du routeur concerné.

Règles générales :

- Autoriser les requêtes bootp/DHCP.
- Autoriser DNS vers `10.10.30.10`.
- Autoriser les flux web/Intranet ou Finance selon la politique.
- Autoriser les ICMP nécessaires aux diagnostics.
- Refuser explicitement le reste avec `deny ip any any`.
- Ne pas appliquer d'ACL sur les liaisons série afin de ne pas filtrer OSPF.

Vérifier avec :

```text
show access-lists
show ip interface
ssh -l admin <adresse>
```

La politique détaillée figure dans [recette.md](recette.md).
