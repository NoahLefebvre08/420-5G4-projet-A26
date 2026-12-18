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



### Les PLC (Programmable Logic Controller) ou API (automate programmable industriel)

Tout d'abord, il est important de comprendre ce qu'est un PLC.

Un PLC (Programmable Logic Controller) est un petit ordinateur qui est capable d'effectuer des sorties préprogrammées sur la base d'entrées et d'un ensemble de règles spécifiques et différentes selon le besoin.

Que ce soit dans une application commerciale ou industrielle, les PLC sont autant utilisés pour contrôler des systèmes avec de petites interventions manuelles qui prennent de simples commandes comme marche/arrêt, qu'avec des systèmes bien plus complexes qui prennent en compte des calculs, des séquences spécifiques et une logique particulière.

<img src="../fonctionnement_plc.jpg" alt="Du contrôle simple à l'automatisation complexe avec un PLC" style="max-width: 100%; height: auto; border-radius: 8px;">

### Contexte historique des Programmable Logic Controller.

## Pourquoi et comment les PLC sont-ils apparus ?

**Durant le début des années 1950-1960 :**

Avant l'apparition des PLC, les usines de l'époque utilisaient des outils qui seraient aujourd'hui considérés comme les ancêtres des PLC. Parmi ces anciens outils, on peut nommer **les minuteries à came**, **les relais** et **des contrôleurs en boucle fermée et des séquenceurs comme logique de commande pour la fabrication**.

Ces systèmes étaient faits avec des câbles, ce qui rendait le contrôle de ces machines/systèmes très dur et compliqué, car il fallait constamment faire du recâblage et mettre à jour la documentation. En plus de ça, il était possible qu'un simple fil soit à la mauvaise place pour que le système soit défectueux.

C'est en essayant de corriger ces défauts de fonctionnement que les premiers essais d'utilisation d'ordinateurs pour remplacer les panneaux de relais ont eu lieu.

Le problème, c'est que les ordinateurs de l'époque étaient fragiles et, comme les ordinateurs personnels d'aujourd'hui, réagissaient mal aux conditions des usines avec la chaleur, la poussière, les vibrations et les nombreuses coupures de courant que les usines subissaient.

Un autre problème de ces systèmes était qu'au lieu d'avoir besoin d'électriciens pour arranger les fils, les usines avaient besoin de programmeurs pour régler et réparer les systèmes.

**Début des années 1970 :**

Face à l'échec de ces systèmes, la compagnie General Motors a commandé et demandé la création d'une machine avec des spécifications particulières.

Ce contrat a été pris par une compagnie sous le nom de **Bedford Associates**, où travaillait un certain **Richard E. Morley**, qui est aujourd'hui connu comme le père des PLC.

Effectivement, c'est avec l'aide de son équipe que Richard E. Morley a fabriqué le premier PLC, un ordinateur spécialisé et plus robuste que jamais.

Il a été non seulement pensé pour survivre aux conditions difficiles des usines, mais aussi pour être facilement programmable par des électriciens, principalement grâce au langage **Ladder**, qui est capable d'imiter les anciens schémas de relais.

C'est ainsi que la mise en production du premier modèle de PLC, le Modicon 084, commence. C'est aussi à ce moment-là et dans ce même contexte que le protocole de communication Modbus, dont nous allons parler plus tard au chapitre **...**, a été inventé.

Évidemment, à partir de ce moment jusqu'aux années 80 et 90, les PLC et la manière dont on les exploitait ont continué de se développer, notamment grâce aux ordinateurs qui ont rendu les interfaces plus accessibles et permis un contrôle précis et des résultats efficaces.

Vous pouvez en lire plus sur cette partie de l'histoire des PLC sur :

*[https://plcmastery.com/histoire-de-lautomate-programmable-plc/](https://plcmastery.com/histoire-de-lautomate-programmable-plc/)*

## L'introduction à OpenPLC

### Années 2000

Pour être en mesure de comprendre les raisons qui ont poussé un jeune étudiant à inventer et créer OpenPLC, il faut en premier lieu expliquer les problèmes que l'industrie des PLC avait à cette époque.

Effectivement, durant les années 1990-2000, les PLC ont pris un contrôle presque total dans les usines.

L'utilisation de ceux-ci était essentielle tellement la technologie disponible était un avantage pour la production.

Cependant, l'émergence de toutes ces technologies a laissé aux nombreuses compagnies qui produisaient ces systèmes la liberté de choisir quelques normes de production, le contrôle sur les spécifications, les extensions et l'ergonomie voulues de leurs modèles. Ce concept communément appelé le vendor lock-in ou verrouillage propriétaire a fait en sorte que lorsqu'une usine utilisait un système PLC d'une compagnie, il était extrêmement difficile de faire un changement, car il fallait exclusivement passer par cette compagnie pour avoir des solutions précises à leurs systèmes.

De plus, le coût du matériel ainsi que celui des logiciels qui venaient sous forme de licences étaient considérables, non seulement pour les compagnies qui voulaient investir dans ces systèmes, mais aussi pour les écoles d'ingénierie qui devaient investir dans ces licences de logiciels pour pouvoir donner des cours.

Finalement, le fait que les systèmes et logiciels de l'époque étaient des systèmes fermés (qui ne montraient pas les schémas de production, l'intégralité du code utilisé ou le firmware) faisait en sorte que les gens en charge de la cybersécurité avaient très peu de moyens pour penser à des défenses.

<span id="presentation-openplc"></span>Toutes ces contraintes ont mené à l'apparition de systèmes open source pour venir concurrencer les producteurs de l'époque et c'est aussi le cas avec Thiago Alves qui, pour un projet de fin d'études en ingénierie électrique, décida de créer OpenPLC, une plateforme open source d'automatisation industrielle qui a aidé et qui est vite devenue la plateforme open source la plus utilisée dans le monde de l'automatisation grâce à son respect des normes de l'industrie, son accessibilité hors pair et sa compatibilité avec la plupart des grands langages de contrôle automatisé.




## Comment est ce que openPlc est utilise concretement dans le monde de l'automatisation ?



## Les bases : 

Dans cette partie nous aller parler de plusieurs concept theorique qui v'ont etre esentiel pour la bonne realiser de latelier qui vous aller devoir faire.


### Cycles de scrutation.

Le cycles de scutation est on concept fondamental du fonctionnement des plc.

En effet, les plc ne surveille pas ses entrer sans arret, c'est a la place un cycle durant generalement entre 5 a 15 ms et qui comporte 3 etapes discteint.

#### 1. lire chaque entre en memoire : 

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
z

{{% /expand %}}

- Ensuite ces etas sont convertie en donnees et sont enregistrer dans dans la ram du plc , plus precisement dans la partie nommee la [table image des entres](#def-table-entrees).
Cette pratique est essentille pour que tout au long du cycle le table ne change pas, toutes les [barreaux](#def-barreaux) voit la table de capteur du debut a la fin.

- Cela empeche le haut du programme de voir un etat d'entrer a 0 et le bas de ce programme de voir cet meme entre a 1.



#### 2. Test logique des entrers et ecriture des sortie.
   
   Apres avoir recuperer tout les etat des entrer et les avoir stocker en memoire, le programme effectue la deuximeme partie du cycle qui est separer en 2 etapes.

###### 2-A.  Test Logique : 

  C'est durant cette etape que le CPU execute le programme ecrit par d'editor de texte.
  Pour se faire , il lit les barreaux de maniere sequentielle donc de haut en bas et de droite a gauche.
  Le processeur fait donc des tests logiques selon les conditions qui on ete predeterminer par le code ecrit.
  Ces tests logiques serve a evaluer si les etats des entrers en memoire remplit les conditions par exemple :

  **Condition** : Si l'interupeut est ouvert.

  La processeur  va aller regarder dans la table des entrers pour voir letat de l'interupteur enregistrer.
  Grace au programme de l'utilisateur, va passer cette etat dans la logique donc si **vrai/ouvert (1)** alors repond vrai a la conditions.
  De meme, si le processeur regarde dans la table et voit que que letat enregistrer de l'interupteur est **faux/ferme (0)** alors il passe cet etat dans la logique qui repond faux a la conditions.



###### 2-B. Ecriture des sortie par le programme utilisateur

Apres avoir tout passer les barreaux et avoir fait les tests logique, le programme utilisateur enregistre chacun des resultats dans une autre zone de la memoire RAM appeler la [**Table des sorties**](#def-table-sorties).

C'est important de savoir que a ce moment la aucune sortie physique est activee.
par contre cet etape entraine 3 comportant particulier.

- Anti-scintillement : si un meme bit de sortie change plusieurs fois d'etat dans la table d'image des sorties pendant le calcul du programme, la sortie physique ne clignote pas , elle recevera selement l'etat final de scrutation.

- Cas de double bobine : Si un utilisateur programme la meme sortie sur deux barreaux different, le seul barreaux utiliser serait le dernier dans la file des barreaux.


- Variabilite du temps d'execution : Un autre concept assez important a prendre en compte est que les cycles ne prennent pas un temps fixe ou constant. Effectivement losque le processeur execute et test la logique implemeter par l'utilisateur via le programme, une condition fausse s'execute plus rapidement qu'une condition vrai. 

Voici un exemple qui illustre ce concept :

Si une condition est fausse --> If (lumiere is ouverte &&  temperature < 20 degres  )
 
Ici , puisque les deux conditions doit etre vrai pour continuer, des que on verifie la premiere conditions et quon confirme quelle est fausse on passe au prochain test.
Autrement, si la premiere condition etais vrai , alors on doit aussi verifier la deuxieme condition se qui va naturellment prendre plus de temps.

#### 3. Ecrire chaque sortie

Lorsque le dernier barreaux et resulo et que son resultat est enregistrer, la troisieme etape commence.
Cette derniere etape , encore realiser par le CPU consiste a copier en une seul phase le contenue de la table d'images des sorties vers les modules de sortie pysique.


{{% expand title = "exemple de sortie physique : "%}}  

Comme les entres, les sortie sont aussi trier dans les meme 2 categories deja expliquer dans la premiere partie du cycle de scrutation [↑](#1-lire-chaque-entre-en-memoire-).

Les TOR ( Tout ou rien ) : 

• Électrovanne (solénoïde) : ouvre ou ferme l’arrivée d’air comprimé ou de liquide.
• Voyant lumineux / colonne de signalisation : indique qu’une machine est en marche, en défaut ou prête.
• Bobine de contacteur ou de relais : enclenche un moteur ou un circuit de puissance.
• Sirène / alarme sonore : avertit d’un arrêt d’urgence ou d’un dépassement de seuil.
• Vérin / actionneur simple : pousse ou rétracte une pièce sur un convoyeur.


Les capteur analogique : 


Exemples de sorties analogiques (signal continu, ex. 0–10 V ou 4–20 mA)

• Variateur de fréquence (VFD) : ajuste la vitesse d’un moteur selon une consigne.
• Vanne proportionnelle : règle le débit d’un fluide à 25 %, 50 % ou 80 %.
• Indicateur / afficheur de procédé : affiche un niveau, une pression ou une température sur un cadran

{{% /expand %}}

**Temps de reponse reel** 

Si un operateur appuie sur un bouton de demarrage pendant que le CPU est deja au milieu de l'etape deux [↑](#2-test-logique-des-entrers-et-ecriture-des-sortie). L'entrer n'est pas lue pendant ce cycle, la sortie reste a son encien etat jusqua l'etape 3. L'appui est selement capte lors du prochain cycle , plus precisement durant la 1e , ensuite calculer lors de la 2e etape et finalement applique a la 3e etape.

#### 4e phase.

Meme si le cycle de base de scrutation compte 3 etape , il y a techniquement une 4e etape ou a chaque boucle gere les communication et fait ses diagnostics internes.Cette appeler est communement appeler la maintenance systeme.

#### Le chien de garde :
Pour conclure cette partie technique sur le cycle de scrutation et le fonctionnement des plcs, il est important de vous parler du concept de chien de garde.

c'est un temporisateur matériel/système surveille la durée maximale de chaque cycle. Si un programme reste bloqué (par exemple dans une boucle infinie) et dépasse le temps limite configuré, le watchdog déclenche une erreur système ou une routine de défaut afin d'arrêter l'automate en sécurité


### Modbus



#### Qu'est ce que c'est Modbus :

Pour ne pas entrer dans trop de detail et dans le but de pouvoir vous expliquer l'essentiel, on va vous expliquer qu'est ce que Modbus est assez simplement.

Modbus est un protocole de communication série développé et publié par Modicon® en 1979 pour être utilisé avec ses automates programmables industriels (API ou PLC). Modbus est en faite une methode permettant de transmettre des informations entre des appareils électroniques à l'aide de lignes de communication série.
Cette communication fonctionne grace a un modele classique Client/Serveur.

pour que cette communication marche ,
 
Il y a premierement des appareils qui demande des informations qui eux sont nommees Client Modbus.

Le client a toujours l'initiative , il envoie une requete a un appareil(
par exemple : Demande a l'appareil numero 12 d'envoyer la valeur de la temperature).


Deuxiement , il y a les appareils qui fournissent ces informations et sont appeler serveurs Modbus.
Dans ces apparails on peux compter 
- capteurs
- variateurs
- autres plc

Ces appareils du cote serveur reste silencieux tant qu'on parle pas. Ils repondent uniquement quand leur adresses (qui ne peux etre selement entre 1 et 247 car c'est la limite implimente avec modbus) est appelee. 

#### Les zones de memoires.

Pour que le client et le serveur se comprennent, Modbus sépare la mémoire de chaque appareil en 4 catégories selon la taille des données (1 bit ou 16 bits) et ce qu'on a le droit de faire avec (lire seulement ou lire et écrire) :

- **Coils (Bobines)** — *1 bit (0 ou 1), Lecture / Écriture* : Ce sont les sorties simples de type tout ou rien qu'on peut autant lire que modifier. On s'en sert par exemple pour commander un relais, allumer un voyant ou démarrer et arrêter une pompe.

- **Discrete Inputs (Entrées discrètes)** — *1 bit (0 ou 1), Lecture seule* : C'est le même principe que les coils (juste 0 ou 1), mais on peut seulement les lire parce qu'elles viennent d'un capteur physique qu'on ne peut pas forcer par logiciel. Par exemple, lire l'état d'un bouton-poussoir ou d'un capteur de fin de course.

- **Input Registers (Registres d'entrée)** — *16 bits (nombre entier), Lecture seule* : Quand on a besoin de plus qu'un simple 0 ou 1, on utilise un registre sur 16 bits. Comme il est en lecture seule, il sert à lire une valeur qui vient directement d'un capteur analogique, comme une température ou une pression.

- **Holding Registers (Registres de maintien)** — *16 bits (nombre entier), Lecture / Écriture* : Ce sont aussi des valeurs sur 16 bits, mais cette fois on peut les lire et les modifier. C'est très pratique pour lire ou changer une consigne, comme la vitesse d'un moteur ou un seuil de déclenchement.

Aussi , avec chaque requete qui est envoyer, il y a aussi un **Code de fonction** qui est la facons d'on on indique quelle est l'action qui est voulu. par exemple, FC03 pour lire des Holding register ou FC05 pour ecrire un coil.

### Les varitantes RTU, ASCII et TCP  

Lors qu'il faut faire ou envoyer une requete Modbus, il faut penser a la facons et la maniere dont on va envoyer cette requetes. Pour prendre une decision sur comment on va faire cette envoi il y a plusieurs parametre et critere a prendre en compte.

- Les ports disponibles sur tes appareils
- La distance et la topologie du câblage
- Le nombre d'appareils qui posent des questions (clients)
- La fréquence des requêtes et le volume de données
- Le budget et la simplicité d'installation
- L'environnement électromagnétique
- La cybersécurité et l'isolement

Maintenant que les parametre et critere a prendre en compte sont etablies, je vais vous expliquer et vous presentes les principals manieres disponible d'envoyer ces requetes, en fesant un lien avec quelle parametre chacuns de ces moyens remplient et en donnant des exemples claires.

**Modbus RTU** 

Ici, tous les appareils sont branchés en chaîne sur un simple câble électrique à deux fils. Un seul appareil parle a la fois pour eviter que les signaux ne se melanges. On utilise une requete modbus RTU dans losrqu'il y a des parametre physique et couteuse comme avec les grande installation comme un parce ou on a besoin de 20 a 30 capteur de temperature qui serait doivent etre eparpiller sur une grande surface. Un seul cable a deux fils peux etre passe en guirlande sur 500 mettre facilement et la ou un petit capteur a 30 na pas la place et la puissance pour une carte reseau , il peux tres bien fonctionner avec une puce de serie RTU.


**Modbus  ASCII** 
C'est exactement le même principe et le même câble que RTU, sauf qu'au lieu d'envoyer le message en binaire compact, on l'envoie sous forme de caractères lisibles par un humain (des lettres et des chiffres classiques).

Pour donner un exemple , on peux imaginer que ce type de requete modbus serait plus utiliser dans une vielle usine ou la technologie du RTU pourrait faire bogger le vieux materiel qui pourrait se trouver dans cette usine et ainsi couper la communication.
Pour etre precis dans se qui se passerait losqu'on parle de "Bogue" : 
c'est que Modbus RTU utilise le siclence pour detecter la fin du message et puisque dans certaines technologie enciennes comme une radio a tandance a faires des pauses pendant l'envoi, alors la pause pourrait donner un fausse indication que le message est fini et risque de couper la communication.
Avec ASCII, le message a un debut et une fin defini et donc ne laisse aucune marge d'arreur losqu'on a affaire avec des systemes de communications moins modernes ou lents.

**Modbus TPC** 

Ici, ce n'est plus un  câble série et on fait passer exactement les mêmes ordres Modbus sur un réseau informatique classique (câble Ethernet RJ45, switch, routeur la même technologie qu'on ordi)

C'est d'ailleur cette methode que nous aller expliquer en detail puisque contrairement au autre, vous aller l'utiliser. Effectivement dans le contexte de notre atelier qui porte sur Une usine vertuelle qui va utiliser un plc virtuelle, vous aller devoir faire une connexion modbus TPC. Avant de continuer dans les specifications du fonctionnement de la requetes Modbus TPC que vous aller devoir utiliser, il faut vous presenter les outils que nous aller avoir besoin pour tout le reste du projet.

### OpenPlc 

OpenPlc , comment expliquer dans la partie histoire et contextuelles des notes de cours qui vous pouvez retrouver ici [↑](#presentation-openplc) OpenPlc est plateform logicelle open source d'automate programmable industriel qui est avant tout concus pour programmer, simuler et executer des logiques d'automatisation. 

#### Open Plc Editor/IDE
Comme avec vsCode openPlc a un code editor qui permet d'ecrire la logique que l'on veux. C'est dans ce texte editor que vous aller ecrire le code de logique de l'usine pour completer l'atelier.

#### Open Plc runtime V4
Si openPlc editor est la vsCode , alors openPlc RunTime serait un serveur.
C'est aussi RunTime qui execute la logique compile, qui gere les controlleurs visuels et tout le reste du materiere compatible et connecte.

Maintenant que vous avez une petite idde de ces deux outils , je veux vous faire comprendre le role de ceux-ci dans notre atelier se qui devrait vous eclarer grandement sur leur fonctionnement general, leur utilite mais sourtout pousser votre comprension de qu'est ce quils sont reelement.

Dans notre atelier, il y a 3 chose qui travaille ensemle.

**1 : OpenPlc Editor** 
C'est comme deja expliquer la ou vous aller ecrire votre code qui servera de logique automatise pour faire fonctionner l'usine en fonction de se qui vous lui demander. C'est la ou vous devrez configurer les adresses et une fois pretes, openPlc Editor envoie le programme compile avec Runtime via localHost:8843. 

**2 : OpenPlc Runtime V4** 
Open RunTime est le client Modbus.
C'est lui qui envoie les requetes reseau.
Dans ce contexte un peu donc dire que OpenPlc serait le plc virtuelle qui va faire tourne la boucle du cycle de scrutation, que vous aller utiliser pour prendre les entrers comme un bouton , qui va enuite executer la logique que vous aller faire dans l'editor et qui va finalement renvoyer les sorties et controller les sorties,  par exemple un bras mechanique.

**3 : Usine virtuelle**
factory-web sera votre interface qui simulera une usine 2d en localhost:3000.
C'est ca qui va etre votre serveur Modbus TCP. Elle ecoute sur le port 5020 et attend les requetes d'openPlc.




## Lexique

<span id="def-barreaux">**Barreaux**</span>
: En programmation Ladder (schéma à contacts), un barreau (*rung*) représente une ligne logique d'instructions évaluée de gauche à droite et de haut en bas par le PLC durant le cycle de scrutation.

<span id="def-table-entrees">**Table image des entrées**</span>
: Zone de la mémoire RAM du PLC où est enregistrée une copie figée de l'état de toutes les entrées (capteurs, boutons) au début du cycle de scrutation, afin que tout le programme voie les mêmes états du début à la fin du cycle.

<span id="def-table-sorties">**Table des sorties**</span>
: Zone de la mémoire RAM du PLC où le programme stocke les résultats des tests logiques (commandes destinées aux actionneurs, moteurs, voyants) avant leur écriture physique sur les modules de sortie.

## Sources

Structured Text : 

https://plc3000.com/programming-en/st-language-loops-considered-harmful/
https://www.plcacademy.com/structured-text-tutorial/

Recherches par LLMs en grande partie (Gemini Neon).
