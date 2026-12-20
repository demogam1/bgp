# BGP (BGP At Doors of Autonomous Systems is Simple)

Projet réseau réalisé dans le cadre du cursus 42. L'objectif est de concevoir, configurer et valider une topologie réseau virtuelle complète mettant en œuvre du routage dynamique et de la virtualisation de couche 2 (**VXLAN**, **BGP EVPN** et **OSPF**) sous **GNS3**.

## Architecture & Étapes

Le projet est découpé en plusieurs parties progressives :

- **Partie 1 — GNS3 & conteneurs** : Mise en place de la topologie de base sous GNS3 avec des images Docker personnalisées (routeurs avec **FRRouting** et hôtes sous **Alpine/BusyBox**).
- **Partie 2 — VXLAN statique** : Création d'un tunnel VXLAN entre deux routeurs pour étendre un réseau de couche 2 (Ethernet) au-dessus d'une infrastructure IP de couche 3 (en unicast puis en multicast).
- **Partie 3 — BGP EVPN & OSPF** : Remplacement de la configuration statique par un plan de contrôle dynamique :
  - **OSPF** pour le routage interne (*underlay*).
  - **BGP EVPN** avec un *Route Reflector* pour la découverte automatique des VTEP et la distribution des adresses MAC (*overlay*).

## Stack technique

- Simulation réseau : GNS3
- Routage & Switching : FRRouting (BGP, EVPN, OSPF), VXLAN, `iproute2` / `bridge`
- Conteneurisation : Docker (images routeur et hôte)

## Utilisation

1. Cloner le dépôt :
   ```bash
   git clone [https://github.com/demogam1/bgp.git](https://github.com/demogam1/bgp.git)
   cd bgp
