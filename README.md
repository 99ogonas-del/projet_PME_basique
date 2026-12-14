# Projet 1 – Conception et configuration d'un réseau de PME

Rapport de projet réalisé dans **Cisco Packet Tracer** : segmentation VLAN, liens
trunks 802.1Q, routage inter-VLAN (Router-on-a-Stick), management VLAN 99 et
tests de connectivité.

- Auteur : Alhassane SANOGO (OgonasSec)
- Date : 11 décembre 2026
- Environnement : Cisco Packet Tracer
- Fichier source : `PROJET_1_PME_basique.pkt`

## Livrables

| Fichier | Contenu |
|---|---|
| `PROJET_1_PME_basique_Rapport_COMPLET.pdf` | Rapport complet : 19 pages, 28 captures |
| `PROJET_1_PME_basique_Rapport_COURT.pdf` | Version courte : 13 pages, 19 images |
| `PROJET_1_PME_basique.pkt` | Topologie et configuration source Packet Tracer |
| `texte_pour_le_pdf` | Texte source du rapport |
| `CAP-*.png` | Captures d'écran utilisées dans les rapports |

## Corrections intégrées

1. **VLAN 30 et 99** : les captures `CAP-03b` et `CAP-04b` remplacent les
   anciennes `CAP-03`/`CAP-04`. Les noms corrects sont `INVITES` (VLAN 30) et
   `MANAGEMENT` (VLAN 99).
2. **Ping à 25 % de perte initiale** : `CAP-12b` remplace `CAP-12`. Le test
   PC-ADMIN-01 -> 192.168.20.12 affiche 4 paquets envoyés, 3 reçus, 1 perdu
   (25 %), puis un tracert vers 192.168.30.12. Le tableau de tests est mis à
   jour et la note ARP est conservée.
3. **Table MAC de SW-2** : `CAP-15b` remplace `CAP-15` et contient 5 entrées,
   contre 2 pour l'ancienne capture.
4. **Port Gig0/2 de SW-2** : `CAP-27` documente `show interfaces status`, qui
   montre le port en état `disabled`. La note de sécurité est corrigée en
   conséquence.
5. **Test vers le serveur** : `CAP-28` ajoute le ping vers 192.168.10.52
   (4/4, 0 % de perte), et une ligne `Serveur` est ajoutée au tableau.

## Plan d'adressage

| VLAN | Nom | Réseau | Passerelle (R1) | Équipements |
|---|---|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | 192.168.10.1 | PC-ADMIN-01, 02 / Serveur |
| 20 | COMPTA | 192.168.20.0/24 | 192.168.20.1 | PC-COMPTA-01, 02 |
| 30 | INVITES | 192.168.30.0/24 | 192.168.30.1 | PC-INVITE-01, 02 |
| 99 | MANAGEMENT | 192.168.99.0/24 | 192.168.99.1 | Interfaces de gestion (SVI) |

## Remarque

Les images sont des captures d'écran Packet Tracer ; le fichier `.pkt` reste la
référence de la configuration. Un dossier `projet_PME_basique_archive`, situé
hors de ce dépôt, contient les anciennes captures et les fichiers non utilisés.
