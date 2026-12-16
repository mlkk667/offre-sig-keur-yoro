---
layout: default
title: Offre technique
permalink: /offre-technique/
---

# PARTIE I  OFFRE TECHNIQUE

## Mise en place d'un Système d'Information Géographique de la commune de Keur-Yoro

**Maître d'ouvrage :** Commune de Keur-Yoro

**Prestataire :** [Nom du cabinet]

**Partenaire informatique :** Cabinet GeoDev

**Durée :** 6 mois

---

# 1. Contexte et justification

La commune de Keur-Yoro souhaite mettre en place un Système d'Information Géographique (SIG) pour améliorer la gestion de son territoire et renforcer les capacités de ses services techniques.

Le territoire communal couvre une superficie estimée à environ 8 km², soit 800 hectares, dans le système de coordonnées UTM 28N (EPSG:32628).

Le patrimoine foncier est estimé à environ 12 000 parcelles bâties et non bâties. La commune dispose également d'un fichier Excel recensant environ 7 500 contribuables, dont les adresses sont parfois approximatives.

L'absence d'une base de données géographique centralisée constitue une limite pour la localisation des contribuables, le suivi du patrimoine foncier, la planification urbaine et le recouvrement des taxes locales.

Le présent projet vise ainsi à mettre en place un dispositif intégré associant acquisition géospatiale, enquête de terrain, structuration des données et développement d'une application WebSIG.

# 2. Objectifs du projet

## 2.1. Objectif général

Mettre en place un SIG communal permettant de centraliser, visualiser, analyser et actualiser les informations relatives au foncier, aux contribuables et aux équipements de la commune.

## 2.2. Objectifs spécifiques

- Produire une orthophoto à haute résolution spatiale couvrant les 800 hectares.
- Numériser environ 12 000 parcelles et les bâtiments associés.
- Réaliser une enquête de terrain pour renseigner les informations parcellaires.
- Localiser et rapprocher les 7 500 contribuables recensés.
- Concevoir une base de données géospatiale PostgreSQL/PostGIS.
- Développer une application WebSIG accessible aux services communaux.
- Former les agents techniques, les élus et l'administrateur.

## 2.3. Résultats attendus

À l'issue du projet, la commune disposera :

- D'une orthophoto communale à 5 cm de résolution.
- D'une cartographie numérique du foncier bâti et non bâti.
- D'une base de données parcellaire renseignée.
- D'un fichier fiscal enrichi par des informations géographiques.
- D'une base PostgreSQL/PostGIS documentée.
- D'une application WebSIG opérationnelle.
- D'agents communaux capables d'utiliser et de mettre à jour le système.

# 3. Périmètre de la mission

## 3.1. Prestations incluses

| Domaine | Prestations |
|---|---|
| Acquisition | Drone et levé GNSS |
| Photogrammétrie | Production de l'orthophoto |
| Cartographie | Numérisation parcellaire et bâti |
| Enquête | Collecte mobile sur 12 000 parcelles |
| Fiscalité | Rapprochement avec les 7 500 contribuables |
| Base de données | PostgreSQL/PostGIS |
| Développement | WebSIG et intégration par GeoDev |
| Hébergement | OVHcloud, première année |
| Formation | Agents, élus et administrateur |
| Pilotage | QA/QC, validation et réception |

## 3.2. Prestations exclues

- Cadastre juridique officiel et immatriculation foncière.
- Gestion de l'état civil.
- Acquisition de données hors des 800 hectares communaux.
- Maintenance au-delà de la période contractuelle prévue.
- Hébergement au-delà de la première année.

# 4. Méthodologie et organisation opérationnelle

Le projet sera organisé en cinq phases techniques complémentaires.

## 4.1. Phase 1 : Acquisition drone et levé GNSS

### Acquisition aérienne

L'acquisition sera réalisée par drone sur les 800 hectares de la commune.

| Paramètre | Valeur |
|---|---|
| Superficie | 800 ha |
| GSD cible | 5 cm |
| Hauteur théorique | Environ 183 m |
| Surface moyenne par vol | 50 ha |
| Nombre de vols estimé | 16 |
| Rendement journalier | 6 vols |
| Durée de mission | 4 jours avec marge météo |

Le calcul théorique de la hauteur de vol repose sur les caractéristiques du capteur de référence :

- Taille du pixel : 2,4 µm.
- Distance focale : 8,8 mm.
- GSD cible : 5 cm.

La prestation drone sera assurée par Moustapha Diaby, matériel inclus selon l'hypothèse budgétaire retenue.

Les opérations seront soumises aux autorisations réglementaires et aux conditions météorologiques.

### Levé GNSS

Le levé GNSS permettra de mesurer les points d'appui au sol (GCP) et 15 points de contrôle indépendants.

Ces mesures permettront le géoréférencement de l'orthophoto et l'évaluation indépendante de sa précision.

**Précision visée :**

- RMSE planimétrique ≤ 10 cm.
- Aucun écart supérieur à 20 cm sur les points de contrôle.

## 4.2. Phase 2 : Traitement photogrammétrique

Le cabinet réalisera le traitement photogrammétrique sur une durée estimée à 11 jours.

Les opérations comprendront :

1. Organisation et vérification des images.
2. Calage GNSS.
3. Aérotriangulation.
4. Génération du nuage de points dense.
5. Mosaïquage.
6. Production de l'orthophoto.
7. Contrôle géométrique et production des métadonnées.

### Caractéristiques de l'orthophoto

| Paramètre | Spécification |
|---|---|
| GSD | 5 cm |
| Projection | EPSG:32628 |
| Format | GeoTIFF / COG |
| Métadonnées | ISO 19115 |
| Précision visée | RMSE ≤ 10 cm |

La prestation porte uniquement sur la production de l'orthophoto. La génération d'un MNT ou d'un MNS n'est pas incluse.

## 4.3. Phase 3 : Numérisation parcellaire et bâti

Les 12 000 parcelles estimées seront réparties en cinq zones de travail.

Cinq opérateurs travailleront en parallèle à partir de l'orthophoto.

| Paramètre | Valeur |
|---|---:|
| Nombre de parcelles | 12 000 |
| Nombre de zones | 5 |
| Parcelles par zone | 2 400 |
| Nombre d'opérateurs | 5 |
| Durée indicative | 10 jours ouvrés |
| Charge totale | 50 JH |

### Contrôle qualité

Les contrôles porteront sur :

- La validité géométrique avec `ST_IsValid`.
- La détection des chevauchements anormaux.
- La cohérence des limites parcellaires.
- La correspondance entre bâtiments et parcelles.
- Un taux de complétude de numérisation d'au moins 98 %.

## 4.4. Phase 4 : Enquête de terrain et rapprochement fiscal

### Sélection et formation

Dix jeunes de la commune seront mobilisés pour effectuer les enquêtes.

La formation sera assurée par deux membres du cabinet pendant deux jours.

**Jour 1 : Formation technique**

- Prise en main des tablettes.
- Utilisation de QField ou KoboToolbox.
- Présentation du formulaire de collecte.
- Règles de saisie et contrôle des informations.
- Protection des données personnelles.

**Jour 2 : Exercices pratiques**

- Démonstration sur cinq parcelles.
- Exercices individuels sur vingt parcelles supplémentaires.
- Contrôle de la qualité des fiches.
- Validation de la compréhension du protocole.

### Équipement

13 tablettes seront acquises :

- 10 pour les enquêteurs.
- 3 en réserve.

Modèle de référence : Samsung Galaxy Tab A9, 8,7 pouces, estimée à 100 000 FCFA l'unité.

### Organisation de la collecte

| Indicateur | Valeur |
|---|---:|
| Parcelles à enquêter | 12 000 |
| Temps moyen par parcelle | 5 min |
| Temps total | 60 000 min |
| Charge totale | 1 000 h |
| Charge en journées de 8 h | 125 JH-personne |
| Nombre d'enquêteurs | 10 |
| Durée théorique par enquêteur | 12,5 jours |

L'indemnité journalière est fixée à 10 000 FCFA par enquêteur, dont 2 000 FCFA destinés aux besoins sur place. Aucun transport n'est budgétisé.

### Supervision et contrôle qualité

Le cabinet assurera un contrôle quotidien portant sur :

- La complétude des formulaires.
- La cohérence des informations.
- La qualité des identifiants parcellaires.
- La cohérence de la localisation.
- La détection des doublons.

### Rapprochement fiscal

Les données collectées seront rapprochées du fichier Excel communal de 7 500 contribuables.

L'objectif est d'atteindre au moins 85 % de rapprochement ou de qualification.

Le rapprochement tiendra compte des adresses approximatives, des doublons et des éventuelles informations manquantes.

Il ne constituera pas une validation juridique de la propriété foncière.

## 4.5. Phase 5 : Base de données et développement WebSIG

### Base PostgreSQL/PostGIS

Le cabinet assurera la conception et l'alimentation de la base de données géospatiale.

Les principales tables prévues sont :

| Table | Description |
|---|---|
| Parcelles | Géométrie et caractéristiques parcellaires |
| Bâtiments | Emprises et caractéristiques du bâti |
| Contribuables | Informations du fichier fiscal |
| Droits et occupations | Informations déclaratives |
| Voies | Réseau viaire |
| Redevances | Taxes et redevances locales |
| Équipements | Infrastructures communales |

La base intégrera :

- Le système de coordonnées EPSG:32628.
- Des clés primaires.
- Des relations entre les tables.
- Des index spatiaux GIST.
- Des contraintes de validité géométrique.
- Une documentation du modèle de données.

Elle sera transmise au cabinet GeoDev pour intégration.

### Développement du WebSIG

Le développement et l'intégration seront confiés au cabinet GeoDev.

L'application sera hébergée sur OVHcloud.

Les fonctionnalités prévues sont :

- Cartographie interactive.
- Visualisation des parcelles et bâtiments.
- Consultation des informations parcellaires.
- Recherche et localisation des contribuables.
- Filtres et outils de consultation.
- Visualisation des équipements communaux.
- Gestion des accès selon les profils utilisateurs.

### Hébergement

| Composante | Montant |
|---|---:|
| Nom de domaine .sn | 17 700 FCFA |
| VPS-2 sur 12 mois | 67 041 FCFA |
| Sauvegarde et marge | 25 259 FCFA |
| **Total** | **110 000 FCFA** |

### Formation et transfert de compétences

Une formation de cinq jours sera organisée pour les six agents communaux, les élus et l'administrateur.

Elle portera sur :

- Navigation dans le WebSIG.
- Consultation des parcelles.
- Recherche des contribuables.
- Utilisation des filtres.
- Mise à jour des données.
- Gouvernance et sécurité.
- Sauvegarde des données selon le principe 3-2-1.

La réception comprendra la QA/QC, la VABF, la VSR et l'établissement du procès-verbal final.

# 5. Planning prévisionnel

| Activités | M1 | M2 | M3 | M4 | M5 | M6 |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Cadrage | ● | | | | | |
| Drone et GNSS | ● | | | | | |
| Formation enquêteurs | ● | | | | | |
| Photogrammétrie | ● | ● | | | | |
| Numérisation | | ● | ● | | | |
| Enquête terrain | | ● | ● | ● | | |
| Rapprochement fiscal | | | ● | ● | | |
| Base PostGIS | | ● | ● | ● | | |
| Développement WebSIG | | | ● | ● | ● | |
| Présentation V1 | | | | ● | | |
| Tests et intégration | | | | | ● | ● |
| Formation utilisateurs | | | | | ● | ● |
| Réception définitive | | | | | | ● |

### Jalon intermédiaire : Mois 4

Présentation au conseil municipal de l'orthophoto, des cinq zones numérisées, de l'état d'avancement des enquêtes et des premiers résultats du rapprochement fiscal.

### Jalon final : Mois 6

Livraison de la base intégrée au WebSIG, formation des utilisateurs, validation des fonctionnalités et réception définitive.

# 6. Livrables et critères d'acceptation

| Livrable | Critère |
|---|---|
| Orthophoto | GSD 5 cm et RMSE ≤ 10 cm |
| Fichier orthophoto | GeoTIFF/COG, EPSG:32628 |
| Couche parcellaire | ≥ 98 % des parcelles estimées |
| Couche bâtiments | Géométries valides |
| Base foncière | Données structurées et contrôlées |
| Base fiscale | Objectif de rapprochement ≥ 85 % |
| Base PostGIS | Documentée et indexée |
| WebSIG | Application opérationnelle sur OVHcloud |
| Documentation | Guide technique et utilisateur |
| Formation | Agents, élus et administrateur formés |
| Réception | VABF, VSR et procès-verbal |

# 7. Organisation et responsabilités

| Intervenant | Responsabilités |
|---|---|
| Cabinet prestataire | Pilotage, drone, photogrammétrie, SIG, enquête, base PostGIS et QA/QC |
| Moustapha Diaby | Acquisition aérienne |
| Cabinet GeoDev | Développement et intégration du WebSIG |
| Jeunes enquêteurs | Collecte des informations parcellaires |
| Commune | Données fiscales, facilitation et validation |

---

**Fin de la partie I  Offre technique.**
