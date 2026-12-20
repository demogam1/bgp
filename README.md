# BGP — BGP At Doors of Autonomous Systems is Simple

Projet réseau réalisé dans le cadre du cursus 42. L'objectif est de concevoir, automatiser et valider des topologies réseau virtuelles sous **GNS3** mettant en œuvre des conteneurs Docker, **VXLAN**, **OSPF** et **BGP EVPN** avec **FRRouting (FRR)**.

## Structure du dépôt

```text
.
└── BGB/
    ├── P1/   # Images Docker (routeur FRR + hôte Alpine) et topologie de base GNS3
    ├── P2/   # Tunnels VXLAN statique (unicast) et dynamique (multicast)
    └── P3/   # Underlay OSPF + Overlay BGP EVPN avec Route Reflector
```

## Détail des parties

### Partie 1 — GNS3 & Conteneurs (`BGB/P1/`)
Mise en place des images Docker personnalisées et du projet GNS3 (`P1.gns3project`) :
- **Hôte (`_misaev-1_host`) :** Image basée sur `alpine:latest`.
- **Routeur (`_misaev-2`) :** Image basée sur `ubuntu:latest` avec **FRRouting** (`bgpd`, `ospfd`, `isisd` activés via `daemons`) et les outils réseau (`iputils-ping`, `traceroute`, `curl`).

### Partie 2 — VXLAN Unicast & Multicast (`BGB/P2/`)
Extension d'un domaine de diffusion L2 au-dessus d'un réseau L3 (`10.1.1.0/24`) via un bridge `br0` et une interface `vxlan10` (`VNI 10`, port UDP `4789`, sous-réseau overlay `20.1.1.0/24`) :
- **Unicast statique (`config_vxlan_static.sh <id1> <id2>`) :** Tunnel point-à-point entre deux VTEP.
- **Multicast (`config_vxlan_multicast.sh <id1>`) :** Découverte via le groupe multicast `239.1.1.1`.

### Partie 3 — OSPF & BGP EVPN (`BGB/P3/`)
Remplacement de la configuration statique par un plan de contrôle dynamique :
- **Underlay OSPF (`area 0`) :** Interconnexion en `/30` (`10.1.1.0/30`, `10.1.1.4/30`, `10.1.1.8/30`) et annonce des loopbacks (`1.1.1.1/32` à `1.1.1.4/32`).
- **Route Reflector (`_misaev-RR.sh`) :** Loopback `1.1.1.1/32`, écoute dynamique iBGP (`AS 1`) sur `1.1.1.0/24` avec `address-family l2vpn evpn` et `route-reflector-client`.
- **Routeurs Leaf / VTEP (`_misaev-2.sh`, `_misaev-3.sh`, `_misaev-4.sh`) :** Peering iBGP EVPN vers `1.1.1.1`, pontage `br0` + `vxlan10` (`dstport 4789`) et `advertise-all-vni`.

## Stack technique

- **Simulation réseau :** GNS3 (`P1.gns3project`, `P2.gns3project`, `P3.gns3project`)
- **Routage & Switching :** FRRouting (`bgpd`, `ospfd`, `isisd`), VXLAN, Linux Bridge (`br0`), `bridge-utils`
- **Conteneurisation :** Docker (`ubuntu:latest`, `alpine:latest`)

## Prérequis & Utilisation

1. Cloner le dépôt :
   ```bash
   git clone https://github.com/demogam1/bgp.git
   cd bgp
   ```

2. Construire les images Docker d'une partie (exemple avec `BGB/P3`) :
   ```bash
   cd BGB/P3
   bash start_cmd.sh
   ```

3. Ouvrir le fichier `.gns3project` correspondant (`P1`, `P2` ou `P3`) dans **GNS3** et appliquer les scripts de configuration dans les routeurs concernés.
