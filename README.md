# CCNA Security 182 - Sécurisation d'un réseau multi-sites

Documentation technique du projet NEXORA Technologies : intégration, durcissement, validation et transfert d'exploitation d'un réseau composé d'un siège (HQ) et de deux agences (EST et OUEST).

> **État** : configurations préparées à partir du cahier des charges et à valider sur Packet Tracer. Les résultats de recette sont à renseigner après exécution réelle.

## Objectifs

- Cloisonner les populations par VLAN et contrôler les flux inter-VLAN.
- Protéger la couche 2 contre les boucles, postes pirates, DHCP rogue et violations de port.
- Sécuriser l'administration des équipements avec SSHv2, comptes locaux et filtrage VTY.
- Authentifier les liaisons WAN par PPP CHAP.
- Mettre en place une continuité de service avec LACP, Rapid-PVST et OSPF.
- Conserver une preuve de configuration et réaliser une recette exhaustive.

## Architecture

| Élément | Quantité |
|---|---:|
| Routeurs Cisco 2911 | 3 |
| Switches Cisco 2960 | 5 |
| Serveurs | 4 |
| Postes permanents | 14 |
| PC intrus, serveur rogue et switch de test | 3 équipements de test |

- `R-HQ` relie le siège aux agences par deux liens série.
- `SW-HQ-D`, `SW-HQ-A` et `SW-HQ-B` constituent le cœur du siège.
- `SW-EST` et `SW-OUEST` desservent les agences.
- `SRV-DHCP-DNS`, `SRV-INTRA`, `SRV-FIN` et `SRV-PORTAIL` fournissent les services.

## Documentation

- [Architecture et adressage](docs/architecture.md)
- [Configuration et durcissement](docs/configuration.md)
- [Recette, incidents et livraison](docs/recette.md)

## Tableau de bord

| Domaine | Solutions |
|---|---|
| Segmentation | VLAN 802.1Q, sous-interfaces, routage inter-VLAN |
| Sécurité L2 | VLAN natif 998, VLAN parking 999, Port Security, BPDU Guard, DHCP Snooping |
| Administration | Comptes locaux, SSHv2, ACL VTY, bannière, timeouts |
| WAN | PPP CHAP, OSPF area 0 |
| Redondance | LACP, Rapid-PVST |
| Preuve | Sauvegardes startup-config, journal d'incidents, feuille de recette |

## Prérequis

- Cisco Packet Tracer compatible avec les équipements annoncés.
- Une copie vierge du fichier de travail avant les lots de configuration.
- Les secrets suivants sont à choisir et ne doivent jamais être diffusés :
  - secret enable ;
  - mot de passe du compte `admin` ;
  - mot de passe du compte `support` ;
  - secrets CHAP des liaisons HQ-EST et HQ-OUEST.

## Procédure

1. Construire la topologie et renseigner les câbles.
2. Effectuer les lots A à F dans l'ordre.
3. Sauvegarder une copie après chaque lot.
4. Configurer les serveurs DHCP/DNS.
5. Exécuter les 25 tests T01 à T25.
6. Documenter les incidents et les restaurations.
7. Remplir les résultats, les captures, les versions et les responsabilités.

## Livrables

- Fichier Packet Tracer final.
- Sauvegarde de chaque équipement.
- Captures des tests principaux.
- Journal des incidents.
- Grille de recette complétée.
- Informations d'exploitation : inventaire, adressage, comptes et procédures de secours.

## Informations à compléter

| Information | Valeur |
|---|---|
| Nom / prénom | À compléter |
| Groupe | À compléter |
| Version Packet Tracer | À compléter |
| Responsable de la recette | À compléter |
| Date de validation | À compléter |
