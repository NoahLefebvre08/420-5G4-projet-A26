+++
title = "Notes de cours"
weight = 2
+++


{{% expand title = "Plan de structure des notes de cours"%}}

<summary>📋 Plan détaillé des notes de cours : PLC, OpenPLC et usine virtuelle (3 000 à 3 950 mots)</summary>

# Des panneaux de relais à l'usine virtuelle : comprendre les PLC et OpenPLC

**Public cible :** Étudiants de 5e session en informatique  
**Objectif :** Comprendre l'évolution vers les PLC et OpenPLC afin d'être prêt à programmer un automate virtuel (Docker) pilotant une usine simulée (Python / Web) via Modbus TCP.

## Introduction : IT vs OT et objectif du cours (200 à 300 mots)
- Différence entre l'informatique classique (IT) et les technologies opérationnelles (OT) qui pilotent des machines physiques.
- Annonce du fil conducteur narratif et lien direct avec l'atelier pratique (programmer un PLC virtuel en boucle fermée avec une usine web).

*Transition : Pour comprendre pourquoi les PLC existent, revenons au fonctionnement des usines avant leur apparition.*

## 1. Avant les PLC : le problème à résoudre (450 à 600 mots)

### 1.1 La logique câblée par panneaux de relais
- Fonctionnement des armoires de relais électromécaniques, contacteurs et minuteries câblés physiquement.
- Limites majeures : usure mécanique, pannes difficiles à diagnostiquer et recâblage manuel coûteux à chaque changement de production (ex. changements de modèles automobiles chez General Motors).

### 1.2 Pourquoi les ordinateurs classiques ne suffisaient pas
- Fragilité face à l'environnement industriel (poussière, vibrations, chaleur, interférences électromagnétiques).
- Absence de fonctionnement temps réel déterministe 24/7 et complexité de programmation pour les techniciens d'usine.
- Le besoin exprimé par l'industrie en 1968 (cahier des charges GM Hydra-Matic) : un contrôleur robuste, modulaire et reprogrammable.

*Transition : C'est pour combler cet écart entre relais rigides et ordinateurs fragiles que les PLC ont vu le jour.*

## 2. L'apparition des PLC : une première solution (750 à 950 mots)

### 2.1 Définition, origine et architecture matérielle
- Apparition en 1968–1969 (Modicon 084 de Bedford Associates / Dick Morley, puis Allen-Bradley).
- Composantes clés : alimentation, CPU, modules d'entrées/sorties (E/S) numériques et analogiques isolés, boîtier durci.

### 2.2 Le cycle de scrutation (*scan cycle*)
- Boucle déterministe en 4 étapes : lecture des entrées → exécution de la logique → écriture des sorties → diagnostics/communications.
- **Concepts clés pour l'atelier :** mémoire image des E/S, temps de cycle (quelques millisecondes) et *watchdog timer*.

### 2.3 Programmation selon la norme IEC 61131-3
- Survol de la norme (édition 4.0 publiée en mai 2025, qui retire l'ancien langage IL).
- Focus sur les deux langages utilisés dans l'atelier : **Ladder Diagram (LD)** (logique visuelle héritée des schémas électriques) et **Structured Text (ST)** (syntaxe textuelle proche de Pascal/C, idéale pour des informaticiens).
- **Exemple concret :** Allumer un moteur de convoyeur ou activer un vérin selon l'état d'un capteur et d'un bouton d'arrêt d'urgence, comparé en LD et en ST.

### 2.4 Communication industrielle et Modbus TCP
- Rôle des protocoles industriels pour relier un PLC à des capteurs, écrans HMI ou superviseurs SCADA.
- **Focus atelier sur Modbus TCP (port 502) :** architecture client/serveur, notion de *Coils* (bits E/S numériques) et de *Registers* (valeurs numériques/analogiques comme une température).

*Transition : Bien que les PLC commerciaux soient devenus la norme industrielle, leur modèle économique et logiciel crée de nouveaux obstacles.*

## 3. Les nouvelles limites des PLC traditionnels (400 à 550 mots)

### 3.1 Coûts matériels et verrouillage logiciel (*vendor lock-in*)
- Distinction entre les coûts légitimes liés au matériel certifié/durci et les contraintes propres aux fabricants (IDE propriétaires payants comme TIA Portal ou Studio 5000, licences par poste, portabilité limitée malgré IEC 61131-3).
- Nuance importante : certains fabricants proposent des IDE gratuits d'entrée de gamme ou des plateformes comme CODESYS, mais l'écosystème global reste fermé.

### 3.2 L'effet « boîte noire » et les freins pour l'apprentissage
- Difficulté d'accès pour les étudiants, les PME et les chercheurs (notamment en cybersécurité OT) qui ne peuvent ni acheter le matériel ni inspecter le fonctionnement interne du *runtime*.

*Transition : Ces barrières amènent une question clé : existe-t-il un PLC conforme aux standards industriels, mais libre, transparent et exécutable sur un simple ordinateur ?*

## 4. OpenPLC et l'architecture de notre usine virtuelle (900 à 1 150 mots)

### 4.1 Présentation d'OpenPLC
- Origine académique (créé par Thiago Alves, thèse de doctorat en 2018 à l'Université de l'Alabama à Huntsville ; maintenu par Autonomy Logic).
- Objectifs : ouvrir la « boîte noire » des PLC pour l'enseignement, la recherche et le prototypage en respectant IEC 61131-3.

### 4.2 Les composantes d'OpenPLC utilisées en atelier
- **OpenPLC Editor :** IDE open source (Windows, macOS, Linux) pour écrire le code en ST ou Ladder, déclarer les variables/adresses IEC (`%IX`, `%QX`, `%IW`, `%QW`) et exporter le fichier `.st`.
- **OpenPLC Runtime (en conteneur Docker) :** moteur d'exécution qui compile et exécute le programme en boucle (*scan cycle*) et expose ses E/S sur le réseau via **Modbus TCP (port 502)**.

### 4.3 Comment OpenPLC s'intègre à l'usine virtuelle de l'atelier
- Présentation de l'architecture complète lancée avec `docker compose up` :
  1. **OpenPLC Editor** (sur le poste étudiant) → produit la logique automate (`.st`).
  2. **Conteneur OpenPLC Runtime** → exécute le *scan cycle* et agit comme serveur Modbus TCP (port 502).
  3. **Conteneur Usine virtuelle (Python + `pymodbus` + Web)** → boucle physique toutes les 20 ms qui simule le convoyeur, les capteurs, les vérins et la température, lit/écrit les registres Modbus d'OpenPLC, et diffuse l'état en temps réel par WebSocket vers une interface HTML5 Canvas/JS (`localhost:8000`) permettant d'injecter des pannes en direct.
- **Illustration suggérée :** Schéma d'architecture montrant les 2 conteneurs Docker, les échanges Modbus TCP (port 502) et WebSocket (port 8000), ainsi que le mappage entre une variable IEC (`%IX0.0`, `%QX0.0`) et un élément visuel de l'usine.

### 4.4 Avantages et limites d'OpenPLC face aux PLC commerciaux
- **Avantages :** 100 % gratuit/open source (édition communautaire), portabilité (Docker, Linux, Raspberry Pi, Arduino), parfait pour apprendre et tester sans matériel coûteux.
- **Limites :** pas de certification industrielle de sécurité (SIL) hors boîte, robustesse dépendante du matériel hôte, temps réel logiciel (OS Linux) moins strict qu'un matériel industriel dédié, support communautaire.

*Transition : Cette mise en perspective permet de savoir précisément quand choisir un automate commercial ou une approche ouverte.*

## 5. Conclusion et perspectives (300 à 400 mots)
- Synthèse de l'évolution : relais câblés → PLC → limites propriétaires → OpenPLC et automatisation virtualisée.
- Tableau rapide des cas d'usage pertinents : PLC commerciaux (usines critiques, sécurité certifiée, longévité) vs OpenPLC (apprentissage, recherche OT, prototypage, simulation en laboratoire).
- Ouverture sur la convergence IT/OT, les automates virtualisés (vPLC) et la cybersécurité industrielle.

## Sources principales à consulter
- [OpenPLC Editor — Présentation officielle (Autonomy Logic)](https://autonomylogic.com/products/openplc)
- [OpenPLC Runtime — Architecture et Docker (Autonomy Logic)](https://autonomylogic.com/products/runtime)
- [Documentation OpenPLC — Protocoles de communication](https://edge.autonomylogic.com/docs/openplc-editor/communication)
- [Thèse de doctorat de Thiago Alves (2018) — OpenPLC](https://louis.uah.edu/uah-dissertations/377/)
- [Norme officielle IEC 61131-3:2025](https://webstore.iec.ch/en/publication/68533) et [PLCopen](https://www.plcopen.org/standards/logic/iec-61131-3/)
- [NIST SP 800-82 Rev. 3 — Guide to OT Security](https://csrc.nist.gov/pubs/sp/800/82/r3/final)


{{% /expand %}}




### Les PLC(Programmable Logic Controller) ou API(automate programmable industriel)

Tout d'abord, il est important de comprendre c'est quoi un PLC.

Un plc ou (Programmable Logic Controller), est un petit ordinateur qui est capable d'effectuer des sorties preprogrammer sur le base d'entrer et sur une ensemble de regles specifique et differente selon le besoin.
Que ca soit dans une application commercial ou industriel, les plc sont autant utiliser pour controller des systemes avec des petites intervention manuelle qui prend des simples commandes comme marche/arret, qu'avec des systemes bien plus plus complexe qui prend en compte des calculs, des sequances specifique une logique particuliere.

<img src="fonctionnement_plc.jpg" onerror="this.onerror=null;this.src='../fonctionnement_plc.jpg';" alt="Du contrôle simple à l'automatisation complexe avec un PLC" style="max-width: 100%; height: auto; border-radius: 8px;">

### Contexte historique des Programmable Logic Controller.

## Pouquoi et comment les plc sont apparue ?
 
**Durant le debut des annees 1950-1960:**


Avant l'apparition des plc les usines de l'epoque utilisait des outils qui serait aujourd'hui consider comme les encetres des plcs. parmis ces encien outiles on peut nommer **les minuteries a came**, **les relais** et **des controleurs en boucles fermee et des sequenceurs comme logique de commande pour la fabrication**.

Ces systemes etais faite avec des cables , se qui rendait le controle de ces machines/systemes tres dure et compliquer car il fallais constament faire du recablage et de mettre a jour les documentation. En plus de ca il etais possible qu'un simple fil soit a la mauvaise place pour que le systeme soit defectueux.

C'est en esseyant de corriges ces defaut de fonctionnement que les premiere essaie d'utiliser des ordinateurs pour remplacer les panneaux de relais.
Le probelem , c'est que les ordinateurs de l'epoque etais fragiles et comme les ordinateurs personelle d'aujourd'hui, reagissait mal au condition des usines avec la chaleur, la poussiere, les vibreation et les nombreuses coupure de courant que les usines subissait.
Un autre probleme qu'avant ces systemes est que a la place d'avoir besoins d'electicien pour arranger les fils, les usines avait besoin de programmeur pour regler et reparer les systemes.


**Debut des annees 1970:** 

Face a l'echec de ces systemes,  la compagnie Genaral Motors , on commander et demander la creation d'une machine avec des specifications particuliere.
Se contrat a ete pris par une compagnie sous le nom de **Bedford Associates** ou travaillait un certain **Richard E. Morley.** qui est aujoud'hui connu comme le pere des plc.
Effectivement, c'est avec l'aide de son equipe que Richard E. Morley, on fabriquer le premiere plc, un ordinateur specialise et plus rebuste que jamais. 
Elle a ete non selement penser pour survivre les conditions difficiles des usines mais aussi pour etre facilmeent programmable par des electriciens principalement grace au language **Ladder** qui est capable d'imiter les enciens schemeas de relais.

C'est ainsi que la production des premieres Modicon 084 qui est.

