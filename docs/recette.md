# Recette, incidents et livraison

## Statuts

- `PASS` : tous les sous-tests attendus sont validés.
- `FAIL` : au moins un sous-test échoue.
- `NS` : non simulable dans l'environnement, avec justification.

Une ligne n'est `PASS` que lorsque tous ses sous-tests sont réussis.

## Grille de recette

| ID | Contrôle | Attendu | Résultat |
|---|---|---|---|
| T01 | Inventaire, ports, VLAN | Conformes, sans adresse IP en doublon | À tester |
| T02 | Trunks et VLAN natif | Natif 998, listes VLAN limitées | À tester |
| T03 | Renouvellements DHCP | Sept pools, baux .100 à .199 | À tester |
| T04 | Résolution DNS | Trois noms A vers les bonnes adresses | À tester |
| T05 | Intranet depuis HQ, EST, OUEST | Accès réussi depuis les trois sites | À tester |
| T06 | Finance vers Intranet et Finance | Deux accès réussis | À tester |
| T07 | Invités vers portail | Accès réussi depuis les trois sites | À tester |
| T08 | Clients et invités vers Finance ; invités vers Intranet | Flux refusés | À tester |
| T09 | Client vers gestion ; invité vers autre zone | Flux bloqués | À tester |
| T10 | SSH IT HQ vers huit équipements | Huit connexions autorisées | À tester |
| T11 | SSH IT agence | Local autorisé, distant refusé | À tester |
| T12 | SSH client/invité et Telnet IT | Tous les accès refusés | À tester |
| T13 | Compte support | Élévation via enable refusée | À tester |
| T14 | PPP CHAP et OSPF | Deux liens actifs, deux voisins sur R-HQ | À tester |
| T15 | LACP et STP | Deux agrégats actifs, aucune boucle | À tester |
| T16 | Sauvegardes | Huit startup-config présentes | À tester |
| T17 | Intrus sur SW-HQ-A F0/1 | Port bloqué, poste rétabli après restauration | À tester |
| T18 | Intrus sur SW-HQ-A F0/2 | Trafic bloqué, port restant actif | À tester |
| T19 | Switch de test sur F0/19 | Port err-disabled, puis fermé | À tester |
| T20 | PC sur F0/20 | Aucune connectivité | À tester |
| T21 | DHCP rogue sur F0/18 | Offre rejetée, bail légitime récupéré | À tester |
| T22 | CHAP erroné HQ-EST | EST coupé, OUEST disponible, retour après correction | À tester |
| T23 | Shutdown F0/1 sur SW-HQ-D | Service conservé par F0/2 | À tester |
| T24 | Shutdown Po1 sur SW-HQ-D | Convergence via SW-HQ-B, durée relevée | À tester |
| T25 | Réouverture du fichier final | Protections présentes après redémarrage | À tester |

## Politique de flux

| Source | DNS | Intranet | Finance | Portail | SSH |
|---|---|---|---|---|---|
| Clients | Oui | Oui | Non | Non | Non |
| Finance | Oui | Oui | Oui | Non | Non |
| Invités | Oui | Non | Non | Oui | Non |
| IT siège | Oui | Oui | Oui | Oui | Tous les sites |
| IT agence | Oui | Oui | Non | Non | Site local |

Comptes administratifs :

| Compte | Privilège | Usage |
|---|---:|---|
| `admin` | 15 | Administration complète |
| `support` | 1 | Consultation sans élévation |

## Incidents à documenter

Créer une fiche distincte pour chaque incident : `B3`, `D2`, `D3`, `E3`, `T23`, `T24` et toute anomalie.

| Champ | Contenu |
|---|---|
| Référence | Incident, lot, date |
| Équipement | Nom, modèle, interface, VLAN |
| État initial | Configuration avant test |
| Action | Commandes exécutées |
| Observation | Résultat immédiat |
| Attendu | Comportement cible |
| Vérification | Commande de contrôle |
| Restauration | Étapes de retour à l'état nominal |
| Verdict | PASS, FAIL ou NS |
| Preuve | Captures et horodatage |

## Tests de connexion recommandés

```text
ping <passerelle>
ping <serveur>
ping <autre-site>
tracert <adresse>
ssh -l admin <adresse>
```

Pour les tests DHCP :

```text
ipconfig /renew
ipconfig /all
```

Pour les switchs :

```text
show port-security interface <interface>
show dhcp snooping binding
show spanning-tree
show etherchannel summary
show ip ospf neighbor
show running-config
```

## Checklist de livraison

- [ ] Topologie complète et câblage vérifié.
- [ ] VLAN, trunks, sous-interfaces et adressage validés.
- [ ] WAN, CHAP et OSPF validés.
- [ ] Comptes, SSH, ACL VTY et VLAN de gestion vérifiés.
- [ ] Ports inutilisés fermés.
- [ ] Port Security et BPDU Guard testés.
- [ ] DHCP, DNS et DHCP Snooping testés.
- [ ] ACL appliquées et testées.
- [ ] T01 à T25 renseignés.
- [ ] Startup-config sauvegardée sur chaque équipement.
- [ ] Fichier Packet Tracer final enregistré.
- [ ] Capture des incidents et restaurations joints.
- [ ] Secrets retirés des livrables ou conservés dans un gestionnaire autorisé.
