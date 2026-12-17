# Plateforme d'inspection d'ouvrages par drone

Plateforme SaaS B2B pour inspecter des infrastructures (ponts en béton d'abord, puis centrales solaires, réseaux…)
à partir de photos de drone : détection des défauts par IA, revue humaine, suivi des défauts d'une inspection à
l'autre, rapports PDF et maintenance.

> Ce dépôt présente le projet. Le code source est privé.

## Le parcours

1. **Patrimoine** : sites, ouvrages, composants, carte, criticité.
2. **Inspection** : on dépose les photos du vol (carte SD du drone). Elles sont traitées automatiquement : lecture
   des métadonnées DJI (GPS, altitude, angle de la caméra, distance laser), miniatures, estimation de la résolution
   au sol (mm/pixel).
3. **Analyse IA** : détection des défauts par tuiles sur les images exploitables. Les images trop lointaines sont
   signalées et ignorées.
4. **Revue humaine** : l'inspecteur accepte, corrige ou rejette chaque détection. Les rejets servent ensuite
   d'exemples pour améliorer le modèle.
5. **Défauts** : une détection validée devient un défaut suivi dans le temps (nouveau, stable, aggravé, réparé…).
6. **Rapport** : PDF horodaté et versionné, avec empreinte SHA-256.
7. **Maintenance** : ordre de travail créé depuis un défaut, exécuté par un technicien et vérifié par une autre
   personne.

Le système gère aussi les **images thermiques DJI** (points chauds sur panneaux solaires) et plusieurs domaines
d'inspection : béton, métal, électrique, solaire, réseaux.

## Captures

### Tableau de bord
![Tableau de bord](captures/01-tableau-de-bord.jpg)

### Inspections
![Liste des inspections](captures/02-inspections.jpg)

### Analyse IA d'une inspection
![Analyse IA](captures/03-inspection-analyse-ia.jpg)

### Fichiers du vol et résolution estimée
![Fichiers](captures/04-fichiers-resolution.jpg)

### Revue des détections
![Revue des détections](captures/06-revue-detections.jpg)

### Défauts et rapports
![Défauts et rapports](captures/05-defauts-rapports.jpg)

### Registre des défauts
![Registre des défauts](captures/07-registre-defauts.jpg)

### Maintenance
![Ordres de travail](captures/08-maintenance.jpg)

## Technologies

- Interface web : React, TypeScript, Vite
- API : NestJS, PostgreSQL / PostGIS, isolation des données par client
- Traitement des images et IA : Python, OpenCV, ONNX Runtime
- Stockage des photos : compatible S3
- Rapports : PDF générés automatiquement

## État

MVP fonctionnel. En cours : entraînement d'un modèle de détection des fissures sur des données réelles, puis tests
terrain avec un partenaire revendeur DJI au Maroc.

Les captures montrent des **données de démonstration**. Le détecteur affiché est un modèle de démonstration, pas
encore le modèle entraîné.
