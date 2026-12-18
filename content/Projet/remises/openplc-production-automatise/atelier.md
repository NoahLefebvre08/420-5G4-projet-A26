+++
title = "Atelier"
weight = 2
+++

### Aperçu du résultat final attendu :

<div style="width:100%;height:0;padding-bottom:42%;position:relative;"><iframe src="https://giphy.com/embed/NsjgpbujgL3YQF6n7l" width="100%" height="100%" style="position:absolute" frameBorder="0" class="giphy-embed" allowFullScreen></iframe></div><p><a href="https://giphy.com/gifs/NsjgpbujgL3YQF6n7l">via GIPHY</a></p>

## 1. Mise en place de l'usine virtuelle

Afin de simplifier l'atelier et de se concentrer sur l'essentiel, une très grande partie du travail est déjà complétée pour vous. Ce qu'il vous restera à faire :
1. Configurer (en partie) la connexion entre OpenPLC Editor, OpenPLC Runtime et l'interface web de l'usine.
2. Écrire le code en Structured Text qui gère toutes les entrées/sorties de l'usine.
3. Tester en temps réel le code que vous avez écrit à l'aide de l'interface web de l'usine.

Commencez par vous créer un répertoire de travail vide. Ex. : AtelierPLC.  
Clonez le dépôt Git à l'intérieur : https://github.com/JeremiePrevost0/UsinePLC

Ouvrez un terminal dans le répertoire et lancez :

```powershell
$ cd factory-web
$ npm install
$ npm start
```
(Note : vous aurez besoin de **Node.js** (v18+) installé sur votre machine.)

Ouvrez ensuite **`http://localhost:3000`** dans votre navigateur :
- Vous pouvez basculer temporairement sur **`Test Manuel`** (en haut à droite) pour actionner le moteur et le vérin à la souris et observer la réaction des capteurs.

La partie mini-usine web de l'atelier tourne maintenant. Cependant, il n'y a toujours pas de connexion avec OpenPLC.

## 2. Lancer OpenPLC Runtime v4 et configurer OpenPLC Editor

Prérequis : **Docker Desktop** lancé + **OpenPLC Editor v4** installé sur Windows : https://autonomylogic.com/products/openplc.

Sur Linux : **Docker** installé + OpenPLC Editor v4 installé.  
Pour installer OpenPLC Editor sur Linux :
1. Téléchargez le `.AppImage` sur le site officiel (faites défiler vers le bas et choisissez Linux x64 dans « Other platforms ») : https://autonomylogic.com/products/openplc

<img src="../etapeInstallationOpenPLCLinux.png" alt="installationOpenPLC linux" width="300" height="200">

2. Rendez-le exécutable et lancez-le :
```bash
$ chmod +x OpenPLC*Editor*.AppImage
$ ./OpenPLC*Editor*.AppImage
```

---

### Étape 1 - Lancer le conteneur Docker du runtime OpenPLC

Ouvrez un nouveau terminal à la racine du projet et lancez :
```powershell
$ cd plc-openplc
$ docker compose up -d
```

Le Runtime écoute sur **`localhost:8443`** (pour recevoir vos programmes depuis OpenPLC Editor v4) et peut joindre le serveur Modbus de l'usine via **`host.docker.internal:5020`**.

Vérifiez que le conteneur tourne :
```powershell
$ docker ps
```

Vous devez voir le conteneur `openplc-runtime-v4` actif avec le port 8443 exposé.

### Étape 2 - OpenPLC Editor

- Téléchargez et installez OpenPLC Editor v4 depuis le site officiel d'Autonomy Logic : https://autonomylogic.com/products/openplc

- Lancez OpenPLC Editor et cliquez sur **New Project**.
- Sélectionnez **PLC project** pour le type de projet.
- Donnez un nom au projet et créez un nouveau répertoire vide pour le projet.
- Sélectionnez **Structured Text** pour le langage et mettez 20 ms pour l'intervalle du cycle (`T#20ms`), puis cliquez sur **Create project**.
- Naviguez dans **File -> Import PLCopen XML**.
- Sélectionnez le fichier `Main.xml` situé à la racine du dépôt Git de départ (ce fichier contient la table des variables que vous utiliserez pour coder).

**`Attention : la variable BTN_START a été volontairement supprimée de la table des variables. C'est à vous de l'ajouter, de la nommer, de choisir son type et de trouver son adresse pour le champ "location". (Indice : vous pouvez consulter l'onglet "Aide-mémoire adresses I/O" dans l'interface web pour vous aider.)`**

---

Ensuite, il faut configurer la liaison Modbus TCP :

Dans la barre latérale gauche d'OpenPLC Editor v4 (explorateur du projet), cliquez sur le bouton **+** en haut et sélectionnez **Remote Device**. Renseignez :

- Device name : `UsineVirtuelle`
- Protocol : `Modbus`

Cliquez sur **Create**.

Dans l'onglet `UsineVirtuelle` :
- Transport : TCP/IP
- IP Address : `host.docker.internal` (cette adresse spéciale permet au conteneur Docker OpenPLC de joindre le port 5020 de votre machine)
- Port : 5020
- Timeout : 1000 ms
- Slave ID : 1

Ensuite, dans la section **IO tag Mapping** plus bas, cliquez sur **Import** et sélectionnez le fichier `UsineVirtuelle-io-groups.csv` à la racine du dépôt Git.

Faites un **Ctrl + S** puis dirigez-vous vers **Device -> Configuration**. Remplissez les champs :
- Device : OpenPLC Runtime v4
- IP Address : localhost

Cliquez sur **Connect**. On vous demande de vous connecter : entrez **admin** dans tous les champs, puis cliquez sur **Login**.

Dans la barre tout à gauche, cliquez sur l'icône de dossier avec une flèche vers le bas, puis faites **Build and upload**.

Lorsque la console affiche **« Compilation complete »**, retournez dans votre navigateur sur `localhost:3000`.

Si vous avez correctement complété ces étapes, vous devriez voir *OpenPLC Connecté (:5020 · Polling actif)* en haut de la page et le nombre de trames devrait augmenter rapidement. La lumière jaune de la colonne lumineuse devrait aussi être allumée.

Vous êtes maintenant prêt à programmer le PLC en Structured Text.

---

<img src="../boutonBuild.png" alt="bouton build" width="50" height="50">

Ce bouton sert à compiler votre code et à le téléverser au PLC. Il faudra refaire un *Build and upload* à chaque modification.

<img src="../boutonPlay.png" alt="bouton play" width="50" height="50">

Ce bouton sert à démarrer/stopper le cycle de scrutation du PLC.

---

## 3. Exercices à compléter en Structured Text (les exercices doivent être suivis dans l'ordre)

**Consultez les notes de cours sur Structured Text pour vous aider :** [Guide Structured Text](./structured_text.md)

### Exercice 1

Dans cet exercice, vous allez piloter la mise en service de base de la ligne :

1. **Mise en marche** : lorsque l'opérateur clique sur le bouton **MARCHE** (`BTN_START`), la ligne passe en état de marche et continue de tourner même quand l'opérateur relâche le bouton.
2. **Arrêt normal** : lorsque l'opérateur clique sur le bouton **ARRÊT** (`BTN_STOP`), la ligne s'arrête immédiatement.
3. **Sécurité de base — Arrêt d'urgence** : si l'arrêt d'urgence n'est pas armé (`ESTOP_OK` vaut `FALSE`), la ligne ne doit ni démarrer ni rester en marche.
4. **Pilotage du moteur et des voyants (lumières)** :
   - Tant que la ligne est en marche, le moteur du tapis (`MOTOR_CONV`) tourne et la lumière verte (`LIGHT_GREEN`) est allumée.
   - Lorsque la ligne est à l'arrêt (et que l'arrêt d'urgence est normal/armé), la lumière orange (`LIGHT_YELLOW`) s'allume pour indiquer « machine sous tension en attente ».

### Les variables dont vous avez besoin

Vérifiez dans votre table des variables d'OpenPLC Editor v4 que vous avez bien :
- Les entrées : `BTN_START`, `BTN_STOP`, `ESTOP_OK`
- Les sorties : `MOTOR_CONV`, `LIGHT_GREEN`, `LIGHT_YELLOW`
- Vous allez devoir ajouter une variable interne dans la table des variables qui mémorisera l'état de la ligne (marche/arrêt).
- Par exemple `LigneEnMarche` (type `BOOL`, location `Vide`, valeur initiale **FALSE**).

*(Pourquoi utiliser une variable pour gérer l'état de la ligne plutôt que simplement mettre le moteur `MOTOR_CONV` à `TRUE` ou `FALSE` ? Car il se peut que plus tard, on ait besoin de mettre en pause le tapis pendant 1 seconde le temps que le bras pousse une boîte défectueuse, tout en gardant en mémoire que la ligne est toujours en marche. C'est une bonne habitude de séparer l'état de la ligne et la commande physique du moteur.)*

{{% expand title = "Solution :"%}}

```iecst
LIGNE_EN_MARCHE := (LIGNE_EN_MARCHE OR BTN_START) AND (NOT BTN_STOP) AND ESTOP_OK;
MOTOR_CONV := LIGNE_EN_MARCHE;
LIGHT_GREEN := LIGNE_EN_MARCHE AND ESTOP_OK;
LIGHT_YELLOW := NOT LIGNE_EN_MARCHE AND ESTOP_OK;
```

Cette solution est un exemple. Il y a d'autres façons d'arriver au même résultat.
{{% /expand %}}

### Exercice 2

Pour l'instant, votre tapis transporte toutes les boîtes jusqu'au bac **`SORTIE OK`** tout à droite, y compris les **boîtes orange défectueuses**. Vous avez peut-être remarqué l'alerte rouge sous le dessin : *« X boîte(s) défectueuse(s) non triée(s) ! »*.

Dans cet exercice, vous allez automatiser le poste de tri pour que le vérin pousseur sépare les boîtes défectueuses des bonnes boîtes.

### Observer la mécanique du poste de tri

Au centre du tapis se trouvent deux équipements alignés verticalement :
1. **Les deux capteurs lasers d'inspection** :
   - `SENS_INSPECT` : passe à **TRUE** dès qu'une boîte (bonne ou mauvaise) est présente devant le vérin.
   - `SENS_DEFECT` : passe à **TRUE** seulement si la boîte présente au poste de tri est défectueuse.
2. **Le vérin pneumatique pousseur à rappel** :
   - Quand vous mettez `ACT_PUSHER` à **TRUE**, la tige sort vers le bas et pousse la boîte hors du tapis dans le bac de rejet.
   - Quand la tige atteint le bout de sa course, le capteur de fin de course `PUSHER_EXTENDED` passe à **TRUE**.
   - Quand vous remettez `ACT_PUSHER` à **FALSE**, un ressort interne ramène automatiquement la tige à sa position initiale (`PUSHER_EXTENDED` repasse alors à **FALSE**).

#### Imaginer la séquence d'éjection

On pourrait penser à écrire simplement `ACT_PUSHER := SENS_DEFECT;`.  
Essayez de vous l'imaginer :  
Dès que le vérin commence à pousser la boîte hors du laser, `SENS_DEFECT` devient **FALSE** alors que la boîte n'est poussée qu'à moitié. Le vérin rentrerait trop tôt et laisserait la boîte en travers du tapis.

Aussi, si le tapis continue d'avancer à pleine vitesse pendant l'action du vérin, une nouvelle boîte pourrait percuter la tige encore en mouvement et sortir du tapis.

(À noter que, pour des raisons de limitations de la simulation, le code `ACT_PUSHER := SENS_DEFECT;` marche dans notre usine web. Cependant, nous voulons imiter le codage d'un vrai PLC dans une vraie usine, alors il vous faudra trouver une solution plus élaborée pour réussir l'atelier.)

{{% expand title = "Solution :"%}}

### Approche 1 (simple variable d'état)

C'est l'approche la plus simple. On ajoute une nouvelle variable d'état dans la table des variables (ici `EJECTION_EN_COURS`) et on l'active quand une boîte défectueuse est détectée, à condition que la ligne soit en marche et que le vérin ne soit pas déjà étendu. On réinitialise l'éjection seulement quand le vérin est étendu (fin de l'éjection) ou que la ligne n'est plus en marche.

```iecst
LIGNE_EN_MARCHE := (LIGNE_EN_MARCHE OR BTN_START) AND (NOT BTN_STOP) AND ESTOP_OK;
MOTOR_CONV := LIGNE_EN_MARCHE;
LIGHT_GREEN := LIGNE_EN_MARCHE AND ESTOP_OK;
LIGHT_YELLOW := NOT LIGNE_EN_MARCHE AND ESTOP_OK;

IF LIGNE_EN_MARCHE OR NOT PUSHER_EXTENDED then
EJECTION_EN_COURS := SENS_DEFECT AND SENS_INSPECT;
else
EJECTION_EN_COURS := FALSE;
end_if

ACT_PUSHER := EJECTION_EN_COURS;
```

### Approche 2 (variable d'état + arrêt du tapis pendant l'éjection)

C'est le même principe que juste avant, sauf qu'on arrête le tapis pendant l'éjection, ce qui assure qu'une deuxième boîte collée à une boîte défectueuse n'entrera pas en contact avec le vérin en pleine action de tri.

```iecst
LIGNE_EN_MARCHE := (LIGNE_EN_MARCHE OR BTN_START) AND (NOT BTN_STOP) AND ESTOP_OK;
MOTOR_CONV := LIGNE_EN_MARCHE AND NOT EJECTION_EN_COURS AND NOT PUSHER_EXTENDED;
LIGHT_GREEN := LIGNE_EN_MARCHE AND ESTOP_OK;
LIGHT_YELLOW := NOT LIGNE_EN_MARCHE AND ESTOP_OK;

IF LIGNE_EN_MARCHE OR NOT PUSHER_EXTENDED then
EJECTION_EN_COURS := SENS_DEFECT AND SENS_INSPECT;
else
EJECTION_EN_COURS := FALSE;
end_if

ACT_PUSHER := EJECTION_EN_COURS;
```

Ces solutions sont des exemples. Il y a d'autres façons d'arriver au même résultat.
{{% /expand %}}

### Exercice 3

Donc, jusqu'à maintenant, notre code permet de contrôler le tapis à l'aide de boutons et de trier des boîtes à l'aide de divers capteurs. C'est bien, mais dans la vraie vie, la majorité du code d'un PLC est destinée à détecter quand quelque chose ne va pas et à coordonner les capteurs d'entrée/sortie en conséquence.

La section **2. Injection de Pannes & Anomalies** de l'usine virtuelle vous permet de simuler des pannes réalistes. Votre but dans ce chapitre est de rendre votre programme capable de toutes les détecter et de mettre la ligne en pause si l'une d'entre elles survient.

### Les 4 types de défauts à surveiller

#### Panne 1 - L'arrêt d'urgence (`ESTOP_OK`)
- **Booléen inversé** : au repos normal, le bouton d'arrêt est activé en permanence (`ESTOP_OK = TRUE`). Si un opérateur enclenche le bouton ou si un rat ronge le câble électrique, le courant se coupe (`ESTOP_OK = FALSE`).
- **Condition de défaut** : `NOT ESTOP_OK`.

#### Panne 2 - La surchauffe moteur (`MOTOR_THERMAL_FAULT`)
- Il y a un capteur de température sur le moteur du convoyeur. Celui-ci passe à `TRUE` s'il détecte que le moteur est trop chaud.
- **Condition de défaut** : `MOTOR_THERMAL_FAULT`.

#### Panne 3 - Boîte coincée sur un capteur
- Ce qu'il se passe lors d'un blocage : le moteur est commandé à `TRUE`, mais une boîte reste coincée indéfiniment sous un des capteurs lasers (`SENS_ENTRY`, `SENS_INSPECT` ou `SENS_EXIT`).
- **Indice pour détecter** : si le moteur `MOTOR_CONV` tourne **ET** qu'au moins un des capteurs du tapis (`SENS_ENTRY OR SENS_INSPECT OR SENS_EXIT`) reste bloqué à `TRUE` sans interruption pendant plus de 2,5 secondes, c'est qu'il y a soit un blocage, soit un capteur encrassé bloqué à 1.

#### Panne 4 - Bras mécanique bloqué
- Il peut arriver pour diverses raisons que le bras se bloque au milieu de son action, ce qui l'empêche d'atteindre l'état `PUSHER_EXTENDED` et bloque le reste de la ligne.
- **Indice pour détecter** : si `ACT_PUSHER` est `TRUE` **ET** que la variable `PUSHER_EXTENDED` est toujours `FALSE` au bout de 1,5 seconde, c'est que le vérin est bloqué mécaniquement.

#### Autres informations importantes :

- Il vous faudra une nouvelle variable pour savoir si un défaut est actif. Exemple : `DEFAUT_ACTIF` de type `BOOL`.
- Si une des 4 pannes survient, cette variable passe à `TRUE` et reste verrouillée à `TRUE` même si la cause physique de la panne disparaît. Il faudra que l'opérateur appuie sur le bouton `BTN_RESET` pour qu'elle revienne à `FALSE`.
- Dès que `DEFAUT_ACTIF` est `TRUE`, `LigneEnMarche` passe immédiatement à `FALSE`, le moteur `MOTOR_CONV` se coupe (`FALSE`) et le vérin `ACT_PUSHER` rentre (`FALSE`).
- `LIGHT_RED` s'allume dès que `DEFAUT_ACTIF` est `TRUE` (et les lumières verte et orange s'éteignent).
- L'appui sur `BTN_RESET` n'efface `DEFAUT_ACTIF` **QUE SI plus aucune cause immédiate n'est présente** (c'est-à-dire que `ESTOP_OK` est revenu à `TRUE` et `MOTOR_THERMAL_FAULT` est revenu à `FALSE`).
- Après un `RESET` réussi, la lumière rouge s'éteint, la lumière orange se rallume et la ligne attend un nouvel appui sur `MARCHE` pour repartir (pas de redémarrage surprise après un Reset).
- Les timers `TON` sont vos amis dans cet exercice.

#### Bonus esthétique : faire clignoter la lumière rouge en cas de panne

Si vous voulez vous mettre au défi, vous pouvez essayer d'indiquer un arrêt d'urgence en activant la lumière rouge et d'indiquer une panne en faisant clignoter la lumière rouge. Si vous avez envie d'essayer (totalement optionnel), deux petits timers `TON` qui se relancent mutuellement toutes les `500 ms` permettent de faire un clignoteur universel `Clignotant : BOOL`.

{{% expand title = "Solution :"%}}

```iecst
LIGNE_EN_MARCHE := (LIGNE_EN_MARCHE OR BTN_START) AND (NOT BTN_STOP) AND ESTOP_OK AND NOT DEFAUT_ACTIF;
MOTOR_CONV := LIGNE_EN_MARCHE AND NOT EJECTION_EN_COURS AND NOT PUSHER_EXTENDED AND NOT DEFAUT_ACTIF;

LIGHT_GREEN := LIGNE_EN_MARCHE AND ESTOP_OK AND NOT DEFAUT_ACTIF;
LIGHT_YELLOW := NOT LIGNE_EN_MARCHE AND ESTOP_OK AND NOT DEFAUT_ACTIF;
LIGHT_RED := DEFAUT_ACTIF;

IF LIGNE_EN_MARCHE OR NOT PUSHER_EXTENDED then
EJECTION_EN_COURS := SENS_DEFECT AND SENS_INSPECT;
else
EJECTION_EN_COURS := FALSE;
end_if;

ACT_PUSHER := EJECTION_EN_COURS;

TIMER_CAPTEUR_LASER(
    IN := MOTOR_CONV AND (SENS_ENTRY OR SENS_EXIT OR SENS_INSPECT),
    PT := T#2500ms
);
TIMER_VERIN(
    IN := ACT_PUSHER AND NOT PUSHER_EXTENDED,
    PT := T#1500ms
);

IF ESTOP_OK THEN
SYSTEME_PRET := TRUE;
end_if;

IF (NOT ESTOP_OK AND SYSTEME_PRET) OR MOTOR_THERMAL_FAULT OR TIMER_CAPTEUR_LASER.Q OR TIMER_VERIN.Q THEN
DEFAUT_ACTIF := TRUE;
ELSIF BTN_RESET AND ESTOP_OK AND NOT MOTOR_THERMAL_FAULT THEN
DEFAUT_ACTIF := FALSE;
end_if;
```

La variable `SYSTEME_PRET` sert à déterminer, comme son nom l'indique, que le système est prêt. Au tout début de l'exécution du programme par le PLC, la variable `ESTOP_OK` commence à `FALSE`. Dès que l'usine virtuelle se connecte, elle passe cette variable à `TRUE` et la maintient. Sans cette variable, le programme détecterait tout de suite au lancement une panne et se bloquerait puisque `NOT ESTOP_OK` déclenche `DEFAUT_ACTIF`.

#### Solution complète avec clignotement :

```iecst
LIGNE_EN_MARCHE := (LIGNE_EN_MARCHE OR BTN_START) AND (NOT BTN_STOP) AND ESTOP_OK AND NOT DEFAUT_ACTIF;
MOTOR_CONV := LIGNE_EN_MARCHE AND NOT EJECTION_EN_COURS AND NOT PUSHER_EXTENDED AND NOT DEFAUT_ACTIF;

LIGHT_GREEN := LIGNE_EN_MARCHE AND ESTOP_OK AND NOT DEFAUT_ACTIF;
LIGHT_YELLOW := NOT LIGNE_EN_MARCHE AND ESTOP_OK AND NOT DEFAUT_ACTIF;
LIGHT_RED := NOT ESTOP_OK OR (DEFAUT_ACTIF AND CLIGNOTANT);

IF LIGNE_EN_MARCHE OR NOT PUSHER_EXTENDED then
EJECTION_EN_COURS := SENS_DEFECT AND SENS_INSPECT;
else
EJECTION_EN_COURS := FALSE;
end_if;

ACT_PUSHER := EJECTION_EN_COURS;

TIMER_CAPTEUR_LASER(
    IN := MOTOR_CONV AND (SENS_ENTRY OR SENS_EXIT OR SENS_INSPECT),
    PT := T#2500ms
);
TIMER_VERIN(
    IN := ACT_PUSHER AND NOT PUSHER_EXTENDED,
    PT := T#1500ms
);

IF ESTOP_OK THEN
SYSTEME_PRET := TRUE;
end_if;

IF (NOT ESTOP_OK AND SYSTEME_PRET) OR MOTOR_THERMAL_FAULT OR TIMER_CAPTEUR_LASER.Q OR TIMER_VERIN.Q THEN
DEFAUT_ACTIF := TRUE;
ELSIF BTN_RESET AND ESTOP_OK AND NOT MOTOR_THERMAL_FAULT THEN
DEFAUT_ACTIF := FALSE;
end_if;

TIMER_CLIGNOTE_OFF(IN := NOT TIMER_CLIGNOTE_ON.Q, PT := T#500ms);
TIMER_CLIGNOTE_ON(IN := TIMER_CLIGNOTE_OFF.Q, PT := T#500ms);
CLIGNOTANT := TIMER_CLIGNOTE_OFF.Q;
```

Cette solution est un exemple. Il y a d'autres façons d'arriver au même résultat.
{{% /expand %}}

---