+++
title = "Notes de cours"
weight = 2
+++

## Les PLC (Programmable Logic Controller) ou API (automate programmable industriel)

Tout d'abord, il est important de comprendre ce qu'est un PLC.

Un PLC (Programmable Logic Controller) est un petit ordinateur qui est capable d'effectuer des sorties préprogrammées sur la base d'entrées et d'un ensemble de règles spécifiques et différentes selon le besoin.

Que ce soit dans une application commerciale ou industrielle, les PLC sont autant utilisés pour contrôler des systèmes avec de petites interventions manuelles qui prennent de simples commandes comme marche/arrêt, qu'avec des systèmes bien plus complexes qui prennent en compte des calculs, des séquences spécifiques et une logique particulière.

<img src="../images/fonctionnement_plc.jpg" alt="Du contrôle simple à l'automatisation complexe avec un PLC" style="max-width: 100%; height: auto; border-radius: 8px;">

## Contexte historique des Programmable Logic Controllers

### Pourquoi et comment les PLC sont-ils apparus ?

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

Cependant, l'émergence de toutes ces technologies a laissé aux nombreuses compagnies qui produisaient ces systèmes la liberté de choisir quelques normes de production, le contrôle sur les spécifications, les extensions et l'ergonomie voulues de leurs modèles. Ce concept communément appelé le *vendor lock-in* ou verrouillage propriétaire a fait en sorte que lorsqu'une usine utilisait un système PLC d'une compagnie, il était extrêmement difficile de faire un changement, car il fallait exclusivement passer par cette compagnie pour avoir des solutions précises à leurs systèmes.

De plus, le coût du matériel ainsi que celui des logiciels qui venaient sous forme de licences étaient considérables, non seulement pour les compagnies qui voulaient investir dans ces systèmes, mais aussi pour les écoles d'ingénierie qui devaient investir dans ces licences de logiciels pour pouvoir donner des cours.

Finalement, le fait que les systèmes et logiciels de l'époque étaient des systèmes fermés (qui ne montraient pas les schémas de production, l'intégralité du code utilisé ou le firmware) faisait en sorte que les gens en charge de la cybersécurité avaient très peu de moyens pour penser à des défenses.

<span id="presentation-openplc"></span>Toutes ces contraintes ont mené à l'apparition de systèmes open source pour venir concurrencer les producteurs de l'époque et c'est aussi le cas avec Thiago Alves qui, pour un projet de fin d'études en ingénierie électrique, décida de créer OpenPLC, une plateforme open source d'automatisation industrielle qui a aidé et qui est vite devenue la plateforme open source la plus utilisée dans le monde de l'automatisation grâce à son respect des normes de l'industrie, son accessibilité hors pair et sa compatibilité avec la plupart des grands langages de contrôle automatisé.

## Comment est-ce qu'OpenPLC est utilisé concrètement dans le monde de l'automatisation ?

## Les bases :

Dans cette partie, nous allons parler de plusieurs concepts théoriques qui vont être essentiels pour la bonne réalisation de l'atelier que vous allez devoir faire.

### Cycles de scrutation

Le cycle de scrutation est un concept fondamental du fonctionnement des PLC.

En effet, les PLC ne surveillent pas leurs entrées sans arrêt : c'est à la place un cycle durant généralement entre 5 et 15 ms et qui comporte 3 étapes distinctes.

#### 1. Lire chaque entrée en mémoire :

- Au début du cycle, le processeur lit l'état électrique de toutes les entrées câblées sur les modules d'E/S.

{{% expand title = "Exemple d'entrées câblées : "%}}

Les entrées sont triées en 2 catégories.

Les TOR (Tout ou rien) :
Ici, les états possibles pour les entrées sont 0 ou 1, parce que le bouton peut seulement être relâché / circuit ouvert (0) ou appuyé / circuit fermé (1).

- Boutons-poussoirs
- Interrupteur de fin de course
- Capteur de proximité

Les capteurs analogiques :

Contrairement aux TOR, les capteurs analogiques peuvent avoir une plage de valeurs continues (ou variées), avec des valeurs comme la pression ou la chaleur.

- Capteur de chaleur
- Capteur de lumière
- Capteur de son
- Capteur de pression

{{% /expand %}}

- Ensuite, ces états sont convertis en données et sont enregistrés dans la RAM du PLC, plus précisément dans la partie nommée la [table image des entrées](#def-table-entrees).
Cette pratique est essentielle pour que, tout au long du cycle, la table ne change pas : tous les [barreaux](#def-barreaux) (en Ladder) ou les lignes d'instructions (en Structured Text) voient la table de capteurs du début à la fin.

- Cela empêche le haut du programme de voir un état d'entrée à 0 et le bas de ce programme de voir cette même entrée à 1.

#### 2. Test logique des entrées et écriture des sorties.

Après avoir récupéré tous les états des entrées et les avoir stockés en mémoire, le programme effectue la deuxième partie du cycle, qui est séparée en 2 étapes.

##### 2-A. Test logique :

C'est durant cette étape que le CPU exécute le programme écrit dans l'éditeur de texte.
Pour ce faire, il lit les barreaux de manière séquentielle, donc de haut en bas et de gauche à droite.
Le processeur fait donc des tests logiques selon les conditions qui ont été prédéterminées par le code écrit.
Ces tests logiques servent à évaluer si les états des entrées en mémoire remplissent les conditions, par exemple :

**Condition** : Si le bouton est appuyé (circuit fermé).

Le processeur va aller regarder dans la table des entrées pour voir l'état enregistré de l'interrupteur.
Grâce au programme de l'utilisateur, il va passer cet état dans la logique : donc, si l'état est **vrai / circuit fermé (1)**, alors il répond vrai à la condition.
De même, si le processeur regarde dans la table et voit que l'état enregistré de l'interrupteur est **faux / circuit ouvert (0)**, alors il passe cet état dans la logique, qui répond faux à la condition.

##### 2-B. Écriture des sorties par le programme utilisateur

Après avoir passé tous les barreaux et avoir fait les tests logiques, le programme utilisateur enregistre chacun des résultats dans une autre zone de la mémoire RAM appelée la [**Table des sorties**](#def-table-sorties).

Il est important de savoir qu'à ce moment-là, aucune sortie physique n'est activée.
Par contre, cette étape entraîne 3 comportements particuliers :

- Anti-scintillement : si un même bit de sortie change plusieurs fois d'état dans la table image des sorties pendant le calcul du programme, la sortie physique ne clignote pas ; elle recevra seulement l'état final de la scrutation.

- Cas de double bobine : si un utilisateur programme la même sortie sur deux barreaux différents, le seul barreau utilisé sera le dernier dans la file des barreaux.

- Variabilité du temps d'exécution : un autre concept assez important à prendre en compte est que les cycles ne prennent pas un temps fixe ou constant. Effectivement, lorsque le processeur exécute et teste la logique implémentée par l'utilisateur via le programme, une condition fausse s'exécute plus rapidement qu'une condition vraie.

Voici un exemple qui illustre ce concept :

Si une condition est fausse --> `IF LumiereAllumee AND Temperature < 20 THEN`

Ici, puisque les deux conditions doivent être vraies pour continuer, dès qu'on vérifie la première condition et qu'on confirme qu'elle est fausse, on passe au prochain test.
Autrement, si la première condition était vraie, alors on devrait aussi vérifier la deuxième condition, ce qui va naturellement prendre plus de temps.

#### 3. Écrire chaque sortie

Lorsque le dernier barreau est résolu et que son résultat est enregistré, la troisième étape commence.
Cette dernière étape, encore réalisée par le CPU, consiste à copier en une seule phase le contenu de la table image des sorties vers les modules de sortie physiques.

{{% expand title = "Exemple de sorties physiques : "%}}

Comme les entrées, les sorties sont aussi triées dans les mêmes 2 catégories déjà expliquées dans la première partie du cycle de scrutation [↑](#1-lire-chaque-entrée-en-mémoire-).

Les TOR (Tout ou rien) :

• Électrovanne (solénoïde) : ouvre ou ferme l’arrivée d’air comprimé ou de liquide.
• Voyant lumineux / colonne de signalisation : indique qu’une machine est en marche, en défaut ou prête.
• Bobine de contacteur ou de relais : enclenche un moteur ou un circuit de puissance.
• Sirène / alarme sonore : avertit d’un arrêt d’urgence ou d’un dépassement de seuil.
• Vérin / actionneur simple : pousse ou rétracte une pièce sur un convoyeur.

Les sorties analogiques :

Exemples de sorties analogiques (signal continu, ex. 0–10 V ou 4–20 mA) :

• Variateur de fréquence (VFD) : ajuste la vitesse d’un moteur selon une consigne.
• Vanne proportionnelle : règle le débit d’un fluide à 25 %, 50 % ou 80 %.
• Indicateur / afficheur de procédé : affiche un niveau, une pression ou une température sur un cadran.

{{% /expand %}}

**Temps de réponse réel**

Si un opérateur appuie sur un bouton de démarrage pendant que le CPU est déjà au milieu de l'étape deux [↑](#2-test-logique-des-entrées-et-écriture-des-sorties), l'entrée n'est pas lue pendant ce cycle et la sortie reste à son ancien état jusqu'à l'étape 3. L'appui est seulement capté lors du prochain cycle, plus précisément durant la 1re étape, ensuite calculé lors de la 2e étape et finalement appliqué à la 3e étape.

#### 4e phase

Même si le cycle de base de scrutation compte 3 étapes, il y a techniquement une 4e étape où, à chaque boucle, le processeur gère les communications et fait ses diagnostics internes. Cette étape est communément appelée la maintenance système.

#### Le chien de garde :

Pour conclure cette partie technique sur le cycle de scrutation et le fonctionnement des PLC, il est important de vous parler du concept de chien de garde.

C'est un temporisateur matériel/système qui surveille la durée maximale de chaque cycle. Si un programme reste bloqué (par exemple dans une boucle infinie) et dépasse le temps limite configuré, le *watchdog* déclenche une erreur système ou une routine de défaut afin d'arrêter l'automate en sécurité.

### Modbus

#### Qu'est-ce que c'est, Modbus :

Pour ne pas entrer dans trop de détails et dans le but de pouvoir vous expliquer l'essentiel, on va vous expliquer ce qu'est Modbus assez simplement.

Modbus est un protocole de communication série développé et publié par Modicon® en 1979 pour être utilisé avec ses automates programmables industriels (API ou PLC). Modbus est en fait une méthode permettant de transmettre des informations entre des appareils électroniques à l'aide de lignes de communication série.
Cette communication fonctionne grâce à un modèle classique Client/Serveur.

Pour que cette communication marche :

Il y a premièrement des appareils qui demandent des informations, qui eux sont nommés clients Modbus.

Le client a toujours l'initiative : il envoie une requête à un appareil (par exemple : demander à l'appareil numéro 12 d'envoyer la valeur de la température).

Deuxièmement, il y a les appareils qui fournissent ces informations et qui sont appelés serveurs Modbus.
Dans ces appareils, on peut compter :
- capteurs
- variateurs
- autres PLC

Ces appareils du côté serveur restent silencieux tant qu'on ne leur parle pas. Ils répondent uniquement quand leur adresse (qui peut seulement être entre 1 et 247, car c'est la limite implémentée avec Modbus) est appelée.

#### Les zones de mémoire

Pour que le client et le serveur se comprennent, Modbus sépare la mémoire de chaque appareil en 4 catégories selon la taille des données (1 bit ou 16 bits) et ce qu'on a le droit de faire avec (lire seulement ou lire et écrire) :

- **Coils (Bobines)** — *1 bit (0 ou 1), Lecture / Écriture* : Ce sont les sorties simples de type tout ou rien qu'on peut autant lire que modifier. On s'en sert par exemple pour commander un relais, allumer un voyant ou démarrer et arrêter une pompe.

- **Discrete Inputs (Entrées discrètes)** — *1 bit (0 ou 1), Lecture seule* : C'est le même principe que les coils (juste 0 ou 1), mais on peut seulement les lire parce qu'elles viennent d'un capteur physique qu'on ne peut pas forcer par logiciel. Par exemple, lire l'état d'un bouton-poussoir ou d'un capteur de fin de course.

- **Input Registers (Registres d'entrée)** — *16 bits (nombre entier), Lecture seule* : Quand on a besoin de plus qu'un simple 0 ou 1, on utilise un registre sur 16 bits. Comme il est en lecture seule, il sert à lire une valeur qui vient directement d'un capteur analogique, comme une température ou une pression.

- **Holding Registers (Registres de maintien)** — *16 bits (nombre entier), Lecture / Écriture* : Ce sont aussi des valeurs sur 16 bits, mais cette fois on peut les lire et les modifier. C'est très pratique pour lire ou changer une consigne, comme la vitesse d'un moteur ou un seuil de déclenchement.

Aussi, avec chaque requête qui est envoyée, il y a un **code de fonction**, qui est la façon dont on indique quelle est l'action voulue. Par exemple, FC03 pour lire des *Holding Registers* ou FC05 pour écrire un *Coil*.

#### Les variantes RTU, ASCII et TCP

Lorsqu'il faut faire ou envoyer une requête Modbus, il faut penser à la façon et à la manière dont on va envoyer cette requête. Pour prendre une décision sur comment on va faire cet envoi, il y a plusieurs paramètres et critères à prendre en compte :

- Les ports disponibles sur vos appareils
- La distance et la topologie du câblage
- Le nombre d'appareils qui posent des questions (clients)
- La fréquence des requêtes et le volume de données
- Le budget et la simplicité d'installation
- L'environnement électromagnétique
- La cybersécurité et l'isolement

Maintenant que les paramètres et critères à prendre en compte sont établis, je vais vous expliquer et vous présenter les principales manières disponibles d'envoyer ces requêtes, en faisant un lien avec les paramètres que chacun de ces moyens remplit et en donnant des exemples clairs.

**Modbus RTU**

Ici, tous les appareils sont branchés en chaîne sur un simple câble électrique à deux fils. Un seul appareil parle à la fois pour éviter que les signaux ne se mélangent. On utilise une requête Modbus RTU lorsqu'il y a des paramètres physiques et coûteux, comme avec les grandes installations telles qu'un parc où on a besoin de 20 à 30 capteurs de température qui doivent être éparpillés sur une grande surface. Un seul câble à deux fils peut être passé en guirlande sur 500 mètres facilement et, là où un petit capteur à 30 $ n'a pas la place ni la puissance pour une carte réseau, il peut très bien fonctionner avec une puce série RTU.

**Modbus ASCII**

C'est exactement le même principe et le même câble que RTU, sauf qu'au lieu d'envoyer le message en binaire compact, on l'envoie sous forme de caractères lisibles par un humain (des lettres et des chiffres classiques).

Pour donner un exemple, on peut imaginer que ce type de requête Modbus serait plus utilisé dans une vieille usine où la technologie du RTU pourrait faire boguer le vieux matériel qui pourrait se trouver dans cette usine et ainsi couper la communication.
Pour être précis dans ce qui se passerait lorsqu'on parle de « bogue » :
c'est que Modbus RTU utilise le silence pour détecter la fin du message et, puisque certaines technologies anciennes comme une radio ont tendance à faire des pauses pendant l'envoi, alors la pause pourrait donner une fausse indication que le message est fini et risquerait de couper la communication.
Avec ASCII, le message a un début et une fin définis et ne laisse donc aucune marge d'erreur lorsqu'on a affaire à des systèmes de communication moins modernes ou lents.

**Modbus TCP**

Ici, ce n'est plus un câble série et on fait passer exactement les mêmes ordres Modbus sur un réseau informatique classique (câble Ethernet RJ45, switch, routeur : la même technologie qu'un ordinateur).

C'est d'ailleurs cette méthode que nous allons expliquer en détail puisque, contrairement aux autres, vous allez l'utiliser. Effectivement, dans le contexte de notre atelier qui porte sur une usine virtuelle qui va utiliser un PLC virtuel, vous allez devoir faire une connexion Modbus TCP. Pour continuer dans les spécifications du fonctionnement de la requête Modbus TCP que vous allez devoir utiliser, il faut vous présenter les outils dont nous allons avoir besoin pour tout le reste du projet.

### OpenPLC

OpenPLC, comme expliqué dans la partie historique et contextuelle des notes de cours que vous pouvez retrouver ici [↑](#presentation-openplc), est une plateforme logicielle open source d'automate programmable industriel qui est avant tout conçue pour programmer, simuler et exécuter des logiques d'automatisation.

#### OpenPLC Editor / IDE

Comme avec VS Code, OpenPLC a un *code editor* qui permet d'écrire la logique que l'on veut. C'est dans ce *text editor* que vous allez écrire le code de logique de l'usine pour compléter l'atelier.

#### OpenPLC Runtime v4

Si OpenPLC Editor est le VS Code, alors OpenPLC Runtime serait un serveur.
C'est aussi le Runtime qui exécute la logique compilée, qui gère l'interface web de supervision et les entrées/sorties virtuelles, ainsi que tout le reste du matériel compatible et connecté.

Maintenant que vous avez une petite idée de ces deux outils, je veux vous faire comprendre le rôle de ceux-ci dans notre atelier, ce qui devrait vous éclairer grandement sur leur fonctionnement général et leur utilité, mais surtout pousser votre compréhension de ce qu'ils sont réellement.

Dans notre atelier, il y a 3 choses qui travaillent ensemble.

**1 : OpenPLC Editor**
C'est, comme déjà expliqué, là où vous allez écrire votre code qui servira de logique automatisée pour faire fonctionner l'usine en fonction de ce que vous lui demandez. C'est là où vous devrez configurer les adresses et, une fois prêtes, OpenPLC Editor envoie le programme compilé au Runtime via localhost:8443.

**2 : OpenPLC Runtime v4**
OpenPLC Runtime est le client Modbus.
C'est lui qui envoie les requêtes réseau.
Dans ce contexte, on peut donc dire qu'OpenPLC serait le PLC virtuel qui va faire tourner la boucle du cycle de scrutation, que vous allez utiliser pour prendre les entrées comme un bouton, qui va ensuite exécuter la logique que vous allez faire dans l'éditeur et qui va finalement renvoyer les sorties et contrôler les sorties, par exemple un bras mécanique.

**3 : Usine virtuelle**
`factory-web` sera votre interface qui simulera une usine 2D sur localhost:3000.
C'est ça qui va être votre serveur Modbus TCP. Elle écoute sur le port 5020 et attend les requêtes d'OpenPLC.

Maintenant que vous avez tout le contexte et les informations nécessaires, vous pouvez consulter les notes sur le langage [Structured Text](./structured_text.md), puis passer à l'atelier pour pratiquer et utiliser ces concepts : [Atelier](./atelier.md)

## Lexique

<span id="def-barreaux">**Barreaux**</span>
: En programmation Ladder (schéma à contacts), un barreau (*rung*) représente une ligne logique d'instructions évaluée de gauche à droite et de haut en bas par le PLC durant le cycle de scrutation.

<span id="def-table-entrees">**Table image des entrées**</span>
: Zone de la mémoire RAM du PLC où est enregistrée une copie figée de l'état de toutes les entrées (capteurs, boutons) au début du cycle de scrutation, afin que tout le programme voie les mêmes états du début à la fin du cycle.

<span id="def-table-sorties">**Table des sorties**</span>
: Zone de la mémoire RAM du PLC où le programme stocke les résultats des tests logiques (commandes destinées aux actionneurs, moteurs, voyants) avant leur écriture physique sur les modules de sortie.

## Sources

**PLC et histoire :**
- Wikipédia Automate programmable industriel : https://fr.wikipedia.org/wiki/Programmable_logic_controller
- PLC Mastery — Histoire de l'automate programmable : https://plcmastery.com/histoire-de-lautomate-programmable-plc/
- RealPars — What is a PLC? : https://www.realpars.com/blog/what-is-a-plc

**Cycle de scrutation et bases des PLC :**
- PLC Academy — Tutoriels et bases sur les PLC : https://www.plcacademy.com/
- Wikipedia — Cycle de scrutation (*PLC scan cycle*) : https://en.wikipedia.org/wiki/Programmable_logic_controller#PLC_scan_cycle

**Modbus et variantes (RTU, ASCII, TCP) :**
- Wikipédia  Modbus : https://fr.wikipedia.org/wiki/Modbus
- Simply Modbus — FAQ (principes, zones mémoire, codes de fonction, RTU) : https://www.simplymodbus.ca/FAQ.htm
- Simply Modbus — Modbus ASCII : https://www.simplymodbus.ca/ASCII.htm
- Simply Modbus — Modbus TCP : https://www.simplymodbus.ca/TCP.htm

**OpenPLC :**
- Autonomy Logic — Site officiel : https://autonomylogic.com/
- Autonomy Logic — Page OpenPLC : https://autonomylogic.com/products/openplc
- GitHub — Organisation Autonomy-Logic : https://github.com/Autonomy-Logic
- GitHub — OpenPLC Editor : https://github.com/Autonomy-Logic/openplc-editor
- GitHub — OpenPLC Runtime v4 : https://github.com/Autonomy-Logic/openplc-runtime
- GitHub — OpenPLC v3 (projet original de Thiago Alves) : https://github.com/thiagoralves/OpenPLC_v3

**Structured Text :**
- https://plc3000.com/programming-en/st-language-loops-considered-harmful/
- https://www.plcacademy.com/structured-text-tutorial/

Recherches par LLMs en grande partie (Gemini Neon).
