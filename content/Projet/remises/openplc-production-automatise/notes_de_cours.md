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



**### Les PLC (Programmable Logic Controller) ou API (automate programmable industriel)**

Tout d'abord, il est important de comprendre ce qu'est un PLC.

Un PLC (Programmable Logic Controller) est un petit ordinateur qui est capable d'effectuer des sorties préprogrammées sur la base d'entrées et d'un ensemble de règles spécifiques et différentes selon le besoin.

Que ce soit dans une application commerciale ou industrielle, les PLC sont autant utilisés pour contrôler des systèmes avec de petites interventions manuelles qui prennent de simples commandes comme marche/arrêt, qu'avec des systèmes bien plus complexes qui prennent en compte des calculs, des séquences spécifiques et une logique particulière.

<img src="fonctionnement_plc.jpg" onerror="this.onerror=null;this.src='../fonctionnement_plc.jpg';" alt="Du contrôle simple à l'automatisation complexe avec un PLC" style="max-width: 100%; height: auto; border-radius: 8px;">

**### Contexte historique des Programmable Logic Controller.**

**## Pourquoi et comment les PLC sont-ils apparus ?**
**\*\*Durant le début des années 1950-1960:\*\***

Avant l'apparition des PLC, les usines de l'époque utilisaient des outils qui seraient aujourd'hui considérés comme les ancêtres des PLC. Parmi ces anciens outils, on peut nommer **\*\*les minuteries à came\*\***, **\*\*les relais\*\*** et **\*\*des contrôleurs en boucle fermée et des séquenceurs comme logique de commande pour la fabrication\*\***.

Ces systèmes étaient faits avec des câbles, ce qui rendait le contrôle de ces machines/systèmes très dur et compliqué, car il fallait constamment faire du recâblage et mettre à jour la documentation. En plus de ça, il était possible qu'un simple fil soit à la mauvaise place pour que le système soit défectueux.

C'est en essayant de corriger ces défauts de fonctionnement que les premiers essais d'utilisation d'ordinateurs pour remplacer les panneaux de relais ont eu lieu.

Le problème, c'est que les ordinateurs de l'époque étaient fragiles et, comme les ordinateurs personnels d'aujourd'hui, réagissaient mal aux conditions des usines avec la chaleur, la poussière, les vibrations et les nombreuses coupures de courant que les usines subissaient.

Un autre problème de ces systèmes était qu'au lieu d'avoir besoin d'électriciens pour arranger les fils, les usines avaient besoin de programmeurs pour régler et réparer les systèmes.

**\*\*Début des années 1970:\*\*** 

Face à l'échec de ces systèmes, la compagnie General Motors a commandé et demandé la création d'une machine avec des spécifications particulières.

Ce contrat a été pris par une compagnie sous le nom de **\*\*Bedford Associates\*\***, où travaillait un certain **\*\*Richard E. Morley.\*\***, qui est aujourd'hui connu comme le père des PLC.

Effectivement, c'est avec l'aide de son équipe que Richard E. Morley a fabriqué le premier PLC, un ordinateur spécialisé et plus robuste que jamais.

Il a été non seulement pensé pour survivre aux conditions difficiles des usines, mais aussi pour être facilement programmable par des électriciens, principalement grâce au langage **\*\*Ladder\*\***, qui est capable d'imiter les anciens schémas de relais.

C'est ainsi que la mise en production du premier modèle de PLC, le Modicon 084, commence. C'est aussi à ce moment-là et dans ce même contexte que le protocole de communication Modbus, dont nous allons parler plus tard au chapitre \*\* \*\*, a été inventé.

Évidemment, à partir de ce moment jusqu'aux années 80 et 90, les PLC et la manière dont on les exploitait ont continué de se développer, notamment grâce aux ordinateurs qui ont rendu les interfaces plus accessibles et permis un contrôle précis et des résultats efficaces.

Vous pouvez en lire plus sur cette partie de l'histoire des PLC sur

*\*[https://plcmastery.com/histoire-de-lautomate-programmable-plc/\*](https://plcmastery.com/histoire-de-lautomate-programmable-plc/*)*

**## L'introduction à OpenPLC**

**\*\*### Années 2000\*\***

Pour être en mesure de comprendre les raisons qui ont poussé un jeune étudiant à inventer et créer OpenPLC, il faut en premier lieu expliquer les problèmes que l'industrie des PLC avait à cette époque.

Effectivement, durant les années 1990-2000, les PLC ont pris un contrôle presque total dans les usines.

L'utilisation de ceux-ci était essentielle tellement la technologie disponible était un avantage pour la production.

Cependant, l'émergence de toutes ces technologies a laissé aux nombreuses compagnies qui produisaient ces systèmes la liberté de choisir quelques normes de production, le contrôle sur les spécifications, les extensions et l'ergonomie voulues de leurs modèles. Ce concept communément appelé le vendor lock-in ou verrouillage propriétaire a fait en sorte que lorsqu'une usine utilisait un système PLC d'une compagnie, il était extrêmement difficile de faire un changement, car il fallait exclusivement passer par cette compagnie pour avoir des solutions précises à leurs systèmes.

De plus, le coût du matériel ainsi que celui des logiciels qui venaient sous forme de licences étaient considérables, non seulement pour les compagnies qui voulaient investir dans ces systèmes, mais aussi pour les écoles d'ingénierie qui devaient investir dans ces licences de logiciels pour pouvoir donner des cours.

Finalement, le fait que les systèmes et logiciels de l'époque étaient des systèmes fermés (qui ne montraient pas les schémas de production, l'intégralité du code utilisé ou le firmware) faisait en sorte que les gens en charge de la cybersécurité avaient très peu de moyens pour penser à des défenses.

Toutes ces contraintes ont mené à l'apparition de systèmes open source pour venir concurrencer les producteurs de l'époque et c'est aussi le cas avec Thiago Alves qui, pour un projet de fin d'études en ingénierie électrique, décida de créer OpenPLC, une plateforme open source d'automatisation industrielle qui a aidé et qui est vite devenue la plateforme open source la plus utilisée dans le monde de l'automatisation grâce à son respect des normes de l'industrie, son accessibilité hors pair et sa compatibilité avec la plupart des grands langages de contrôle automatisé.




## Comment est ce que openPlc est utilise concretement dans le monde de l'automatisation ?



### Les bases : 

Dans cette partie nous aller parler de plusieurs concept theorique qui v'ont etre esentiel pour la bonne realiser de latelier qui vous aller devoir faire.


#### Cycles de scrutation.

Le cycles de scutation est on concept fondamental du fonctionnement des plc.

En effet, les plc ne surveille pas ses entrer sans arret, c'est a la place un cycle durant generalement entre 5 a 15 ms et qui comporte 3 etapes discteint.

1. lire chaque entre en memoire : 

- Au debut du cycle , le processeur lit l'etat electrique de toutes les entrer cables sur les modules d'E/S.

{{% expand title = "exemple d'entrer cables : "%}}  

Les entrer sont trier entre 2 categories.

Les TOR ( Tout ou rien ) : 
Ici les etat possile pour les entrers c'est 0 ou 1 parce que le bouton peut selement etre ouvert ou pas.

- boutons poussoirs
- Interupteur de fin de course
- capteur de proximite



Les capteur analogique : 

Contrairement au TOR , les capteur analogique peuvent avoir des etas bien plus charge avec des des valeurs comme la pression, la chaleur.


- capteur chaleur
- capteur lumiere
- capteur de son
- capteur de pression


{{% /expand %}}

Ensuite ces etas sont convertie en donnees et sont enregistrer dans dans la ram du plc , plus precisement dans la partie nommee la table image des entres.
Cette pratique est essentille pour ne pas rencontrer le probeme 

