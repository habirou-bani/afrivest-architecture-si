# 🏢 AFRIVEST GROUP — Concevoir et sécuriser le SI d'un groupe multi-sites

**Projet fil rouge** de mon Bachelor Administrateur systèmes, réseaux et cybersécurité (IMIE Paris, 2026-2027). Projet **individuel**, de l'analyse du besoin jusqu'à la soutenance finale (février 2027).

> **Le cas (fictif)** : AFRIVEST GROUP compte environ 450 personnes et deux métiers, l'assurance et la logistique. Son siège est à **Abidjan** et ses filiales à **Dakar** et **Douala**. Le groupe a **déjà subi un ransomware**. Ma mission est de reconcevoir et sécuriser tout son système d'information.

> 📌 **Projet en cours.** Cette page présente ma démarche et mes choix d'architecture. Les dossiers complets, les configurations et le labo restent privés jusqu'à la soutenance.

## 🗺️ Architecture cible

![Vue d'ensemble des trois sites](schemas/vue-ensemble.png)

### Les principes qui guident chaque choix

| Principe | Concrètement |
|---|---|
| **Défense en profondeur** | Plusieurs barrières successives : une seule défaillance ne suffit pas à un attaquant |
| **Cloisonnement** | 10 zones au siège, 7 par filiale : une attaque reste confinée à sa zone d'entrée |
| **Refus par défaut** | Tout flux entre zones est interdit, sauf s'il est nécessaire et documenté |
| **Aucun point unique de défaillance** | Pare-feu, cœur de réseau, accès Internet et annuaire doublés |
| **Séparer agir et observer** | Administration (bastion + MFA) séparée de la supervision (SIEM en lecture seule) |
| **Exploitable par une petite équipe** | Mêmes équipements, mêmes règles et même console sur les trois sites |

## 🏛️ Le siège d'Abidjan

![Topologie du siège d'Abidjan](schemas/siege-abidjan.png)

- **DMZ entre deux paires de pare-feu de marques différentes** (externes A, internes B). Une faille propre à un constructeur ne suffit pas à traverser les deux barrières. Le portail partenaires est publié derrière un **reverse proxy + WAF**, et une sonde **IDS** analyse le trafic de la DMZ.
- **Administration** uniquement par un **bastion** (double authentification, sessions enregistrées). La **supervision** et le **SIEM** observent sans pouvoir rien modifier.
- **IA isolée** dans sa propre zone, sans accès Internet, en attendant une gouvernance de ces outils.

## 🏬 Les filiales (Dakar, Douala)

![Topologie de la filiale de Dakar](schemas/filiale-dakar.png)

- **Deux pare-feu en haute disponibilité**, avec une fibre et une 4G de secours.
- **Autonomie si la liaison coupe** : un **RODC** (contrôleur de domaine en lecture seule) permet aux employés de se connecter, et un collecteur local continue la supervision.
- **Aucune administration locale** : tout passe par le bastion du siège, à travers le tunnel.

## 🛡️ Protection contre le ransomware : la sauvegarde 3-2-1-1-0

| Règle | Application |
|---|---|
| **3** copies | Production, serveur de sauvegarde, copie hors site |
| **2** supports | Disques du serveur et support amovible |
| **1** hors site | Réplication chiffrée chaque nuit chez un hébergeur à Abidjan |
| **1** immuable / hors ligne | Copie non modifiable pendant 30 jours + sauvegarde hebdomadaire déconnectée |
| **0** erreur | Tests de restauration mensuels, exercice complet chaque trimestre |

Le serveur de sauvegarde est **hors domaine** et c'est lui qui va **chercher** les données : un administrateur du domaine compromis ne peut ni l'atteindre ni effacer les copies.

## 🔗 Interconnexion, routage et filtrage

![Maquette du labo d'interconnexion](schemas/labo-interconnexion.png)

| Sujet | Décision | Pourquoi |
|---|---|---|
| **Liaison entre sites** | Tunnels **IPsec IKEv2** (VTI) sur Internet, 2 chemins indépendants par filiale | Moins cher que le MPLS actuel, et chiffré de bout en bout. Le SD-WAN est surdimensionné pour 3 sites |
| **Routage** | **OSPF multi-zones**, un résumé /16 par site, coût 10 sur la fibre et 20 sur la 4G | Bascule automatique en cas de panne, tables de routage courtes |
| **Adressage** | `10.<site>.<VLAN>.0/24` (10 Abidjan, 20 Dakar, 30 Douala), invités en `172.16.<site>.0/24` | Plan lisible : l'adresse indique le site et la zone |
| **Filtrage** | 19 règles en **refus par défaut**, avec journalisation des refus | Moindre privilège : par exemple, aucun poste utilisateur ne peut atteindre les sauvegardes ou l'administration |

**Labo** sous **PNETLab** : 4 routeurs/pare-feu **VyOS**, un commutateur **Open vSwitch**, un serveur **Debian** en DMZ et des postes VPCS.

## 📅 Avancement

| Étape | Livrable | Statut |
|---|---|---|
| S1 | Note d'analyse : 11 problèmes, risques et impacts | ✅ Validé |
| S2 | Architecture V0 des trois sites | ✅ Validé |
| S3 | Segmentation, plan d'adressage, convention de nommage, cahier des charges | ✅ Validé |
| S4 | Interconnexion, routage, filtrage + labo PNETLab | 🔄 Dossier rédigé, labo en test |
| S5 – S7 | Active Directory et durcissement, virtualisation, analyse de risques **EBIOS RM** | ⏳ En cours |
| S8 – S12 | Réponse aux incidents et ransomware, durcissement, matrice de flux, sécurité des postes, **SIEM** | ⏳ À venir |
| S13 – S17 | Gouvernance de l'IA, incident surprise et **soutenance finale** (26/02/2027) | ⏳ À venir |

## 🧠 Compétences mobilisées

Architecture réseau sécurisée · segmentation et VLAN · plan d'adressage IPv4 · IPsec / VPN site à site · OSPF · filtrage pare-feu · haute disponibilité · Active Directory (RODC, bastion) · stratégie de sauvegarde anti-ransomware · supervision et SIEM · analyse de risques · rédaction de dossiers techniques et justification des choix

---
*Auteur : [Habirou BANI](https://github.com/habirou-bani) · Étudiant Bac+3 Administrateur systèmes, réseaux et cybersécurité — IMIE Paris*
