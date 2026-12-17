# Atelier

### Aperçu du résultat final attendu: 

![demo usine](./ExempleUsineGif.gif)

## 1. Mise en place de l'usine virtuelle

Afin de simplifier l'atelier et de se concentrer sur l'essentiel, une très grande partie du travail est deja complétée pour vous. Ce qu'il vous restera à faire:
1. Configurer (en partie) la connexion entre openPLC editor, openPLC runtime et l'interface web de l'usine.
2. Écrire le code en Structured text qui gère toutes les entrées/sorties de l'usine.
3. Tester en temps réel le code que vous avez écrit à l'aide de l'interface web de l'usine.


Commencez par vous créer un répertoire de travail vide. Ex: AtelierPLC.  
Clonez le dépot git à l'intérieur: https://github.com/JeremiePrevost0/UsinePLC

Ouvrez un terminal dans le répertoire et lancez:

```powershell
$ cd factory-web
$ npm install
$ npm start
```
(Note: vous aurez besoin de **Node.js** (v18+) installé sur votre machine)

Ouvrez ensuite **`http://localhost:3000`** dans votre navigateur :
- Vous pouvez basculer temporairement sur **`Test Manuel`** (en haut à droite) pour actionner le moteur et le vérin à la souris et observer la réaction des capteurs.

La partie mini-usine web de l'atelier tourne maintenant. Cependant, il n'y a toujours pas de connexion avec openPLC.

## 2. Lancer OpenPLC Runtime v4 et configurer OpenPLC editor

Prérequis : **Docker Desktop** lancé + **OpenPLC Editor v4** installé sur Windows : https://autonomylogic.com/products/openplc.

Sur linux : **Docker** installé + OpenPLC Editor v4 installé. 
Pour installer OpenPLC Editor sur linux: 
1. Télécharger le .AppImage sur le site officiel (scroller plus bas et choisir Linux x64 dans other platforms) : https://autonomylogic.com/products/openplc

<img src="etapeInstallationOpenPLCLinux.png" alt="installationOpenPLC linux" width="300" height="200">

2. Rendez-le exécutable et lancez-le :
```bash
$ chmod +x OpenPLC*Editor*.AppImage
$ ./OpenPLC*Editor*.AppImage
```

---

### Étape 1 - Lancer le conteneur docker du runtime openPLC

Ouvrez un nouveau terminal a la racine du projet et lancez :
```powershell
$ cd plc-openplc
$ docker compose up -d
```

Le Runtime écoute sur **`localhost:8443`** (pour recevoir vos programmes depuis OpenPLC Editor v4) et peut joindre le serveur Modbus de l'usine via **`host.docker.internal:5020`**.

Vérifiez que le conteneur tourne : 
```powershell
$ docker ps
```

Vous devez voir le conteneur openplc-runtime-v4 actif avec le port 8443 exposé.

### Etape 2 - OpenPLC editor

- Téléchargez et installez OpenPLC Editor v4 depuis le site officiel d'Autonomy Logic : https://autonomylogic.com/products/openplc

- Lancez OpenPLC Editor et cliquez sur New Project
- Selectionnez PLC project pour le type de projet
- Donnez un nom au projet et créez un nouveau répertoire vide pour le projet
- Selectionnez Structured Text pour le language et mettez 20ms pour l'interval du cycle (T#20ms) puis cliquez sur create project
- Naviguez dans File -> Import PLCopen XML
- Selectionnez le fichier Main.xml situé à la racine du dépot git de départ (Ce fichier contient la table des variables que vous utiliserez pour coder)

**```Attention : La variable BTN_START a étée volontairement supprimé de la table des variables. C'est à vous de l'ajouter, la nommer, choisir son type et trouver son addresse pour le champ "location". (Indice : vous pouvez consulter l'onglet "Aide-mémoire adresses I/O" dans l'interface web pour vous aider.) ```**

---

Ensuite, il faut configurer la liaision modbus TCP :

Dans la barre latérale gauche d'OpenPLC Editor v4 (explorateur du projet), cliquez sur le bouton **+** en haut et sélectionnez Remote Device. Renseignez:

- Device name : UsineVirtuelle
- Protocol : Modbus

Cliquez sur create

Dans l'onglet UsineVirtuelle : 
- Transport : TCP/IP
- IP Address : host.docker.internal (cette adresse spéciale permet au conteneur Docker OpenPLC de joindre le port 5020 de votre machine)
- Port : 5020
- Timeout : 1000 ms
- Slave ID : 1

Ensuite, dans la section IO tag Mapping plus bas, cliquez sur import et selectionnez le fichier UsineVirtuelle-io-groups.csv à la racine du dépot git.

Faites un **ctrl + s** puis dirigez-vous vers Device -> Configuration. Remplissez les champs : 
- Device : OpenPLC Runtime v4
- IP Address : localhost

Cliquez sur connect. On vous demande de vous login: Entrez **admin** dans tous les champs, puis cliquez sur login.

Dans la barre tout a gauche, cliquez sur l'icone de dossier avec une fleche vers le bas, puis faite **Build and upload**.

Lorsque la console affiche **"Compilation complete"**, retournez dans votre navigateur sur localhost:3000

Si vous avez correctement complété ces étapes, vous devriez voir OpenPLC Connecté (:5020 · Polling actif) en haut de la page et le nombre de trames devrait augmenter rapidement. La lumiere jaune de la colonne lumineuse devrait aussi être allumée.

Vous etes maintenant pret a programmer le PLC en Structured Text.

--- 

<img src="boutonBuild.png" alt="bouton build" width="50" height="50">

Ce bouton sert à compiler votre code et à le téléverser au PLC. Il faudra refaire un build and upload à chaque modification

<img src="boutonPlay.png" alt="bouton play" width="50" height="50">

Ce bouton sert à démarrer/stopper le cycle de scrutation du PLC.

---

## 3. Exercices à compléter en Structured Text (les exercices doivent etre suivis dans l'ordre)

**Consultez les notes de cours sur Structured Text pour vous aider:** [Guide Structured Text](./notes_de_cours.md)

### Exercice 1

Dans cet exercice, vous allez piloter la mise en service de base de la ligne :

1. **Mise en marche** : Lorsque l'opérateur clique sur le bouton MARCHE (`BTN_START`), la ligne passe en état de marche et continue de tourner même quand l'opérateur relâche le bouton.
2. **Arrêt normal** : Lorsque l'opérateur clique sur le bouton **ARRÊT** (`BTN_STOP`), la ligne s'arrête immédiatement.
3. **Sécurité de base Arrêt d'Urgence** : Si l'arret d'urgence n'est pas armé (`ESTOP_OK` vaut `FALSE`), la ligne ne doit ni démarrer ni rester en marche.
4. **Pilotage du moteur et des voyants (lumières)** :
   - Tant que la ligne est en marche, le moteur du tapis (`MOTOR_CONV`) tourne et la lumiere verte (`LIGHT_GREEN`) est allumé.
   - Lorsque la ligne est à l'arrêt (et que l'Arrêt d'Urgence est normal/armé), la lumiere orange (`LIGHT_YELLOW`) s'allume pour indiquer "machine sous tension en attente".

### Les variables dont vous avez besoin

Vérifiez dans votre table des variables d'OpenPLC Editor v4 que vous avez bien :
- Les entrées : `BTN_START`, `BTN_STOP`, `ESTOP_OK`
- Les sorties : `MOTOR_CONV` , `LIGHT_GREEN` , `LIGHT_YELLOW` 
- Vous allez devoir ajouter une variable interne dans la table des variable qui mémorisera l'état de la ligne (marche/arrêt)
- Par exemple `LigneEnMarche` (type `BOOL`, location `Vide` valeur initiale **FALSE**)

*(Pourquoi utiliser une variable pour gérer l'état de la ligne plutôt que simplement mettre le moteur `MOTOR_CONV` à true ou false ? Car il se peut que plus tard, on ait besoin de mettre en pause le tapis pendant 1 seconde le temps que le bras pousse une boite défectueuse, tout en gardant en mémoire que la ligne est toujours en marche. C'est une bonne habitude de séparer l'état de la ligne et la commande physique du moteur.)*

<details>
<summary>Solution :</summary>

```iecst
LIGNE_EN_MARCHE := (LIGNE_EN_MARCHE OR BTN_START) AND (NOT BTN_STOP) AND ESTOP_OK;
MOTOR_CONV := LIGNE_EN_MARCHE;
LIGHT_GREEN := LIGNE_EN_MARCHE AND ESTOP_OK;
LIGHT_YELLOW := NOT LIGNE_EN_MARCHE AND ESTOP_OK;
```

Cette solution est un exemple. Il y a d'autres façons d'arriver au même résultat.
</details>

### Exercice 2

Pour l'instant, votre tapis transporte toutes les boîtes jusqu'au bac **`SORTIE OK`** tout à droite, y compris les **boîtes oranges défectueuses** . Vous avez peut-être remarqué l'alerte rouge sous le dessin : *" X boîte(s) défectueuse(s) non triée(s) ! "*.

Dans cet exercice, vous allez automatiser le poste de tri pour que le vérin pousseur sépare les boites défectueuses des bonnes boites.

### Observer la mécanique du poste de tri

Au centre du tapis se trouvent deux équipements alignés verticalement :
1. **Les deux capteurs lasers d'inspection** :
   - `SENS_INSPECT` : passe à **TRUE** dès qu'une boîte (bonne ou mauvaise) est présente devant le vérin.
   - `SENS_DEFECT` : passe à **TRUE** seulement si la boîte présente au poste de tri est défectueuse.
2. **Le vérin pneumatique pousseur à rappel** :
   - Quand vous mettez `ACT_PUSHER` à **TRUE**, la tige sort vers le bas et pousse la boîte hors du tapis dans le Bac de Rejet.
   - Quand la tige atteint le bout de sa course, le capteur de fin de course `PUSHER_EXTENDED` passe à **TRUE**.
   - Quand vous remettez `ACT_PUSHER` à **FALSE**, un ressort interne ramène automatiquement la tige a sa position initiale (`PUSHER_EXTENDED` repasse alors à **FALSE**).

#### Imaginer la séquence d'éjection

On pourrait penser à écrire simplement `ACT_PUSHER := SENS_DEFECT;`.
Essayez de vous l'imaginer :
Dès que le vérin commence à pousser la boîte hors du laser, `SENS_DEFECT` devient **FALSE** alors que la boîte n'est poussée qu'à moitié. Le vérin rentrerait trop tôt et laisserait la boîte en travers du tapis.

Aussi, si le tapis continue d'avancer à pleine vitesse pendant l'action du vérin, une nouvelle boîte pourrait percuter la tige encore en mouvement et sortir du tapis.

(À noter que pour des raisons de limitations de la simulation, le code `ACT_PUSHER := SENS_DEFECT;` marche dans notre usine web. Cependant, nous voulons imiter le codage d'un vrai plc dans une vrai usine, alors il vous faudra trouver une solution plus élaboré pour réussir l'atelier.)

<details>
<summary>Solution :</summary>

### Approche 1 (simple variable d'état)

C'est l'approche la plus simple. On ajoute une nouvelle variable d'état dans la table des variables (ici EJECTION_EN_COURS) et on l'active quand il y a une boite defectueuse détectée à condition que la ligne soit en marche et que le vérin ne soit pas déja étendu. On réinitialise l'éjection seulement quand le vérin est étendu (fin de l'éjéction) ou que la ligne n'est plus en marche.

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

C'est le même principe que juste avant, sauf qu'on arrête le tapis pendant l'éjection, ce qui assure qu'une deuxième boite collée à une boite défectueuse n'entrera pas en contact avec le vérin en pleine action de tri.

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
</details>

### Exercice 3





