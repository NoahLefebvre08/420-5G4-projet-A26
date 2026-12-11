+++
title = "Atelier"
weight = 3
+++

## Résultat final attendu: 

(gif de lusine en marche)

## 1. Mise en place de l'usine virtuelle

Afin de simplifier l'atelier et de se concentrer sur l'essentiel, une très grande partie du travail est deja complétée pour vous. Ce qu'il vous restera à faire:
1. Configurer (en partie) la connexion entre openPLC editor et le conteneur docker de l'usine.
2. Écrire le code en Structured text qui gère toutes les entrées/sorties de l'usine.
3. Tester en temps réel le code que vous avez écrit à l'aide de l'interface web de l'usine.


Commencez par vous créer un répertoire de travail vide. Ex: AtelierPLC.  
Clonez le dépot git à l'intérieur: https://github.com/JeremiePrevost0/UsinePLC

Ouvrez un terminal dans le répertoire et lancez:

```powershell
cd factory-web
npm install
npm start
```
(Note: vous aurez besoin de **Node.js** (v18+) installé sur votre machine)

Ouvrez ensuite **`http://localhost:3000`** dans votre navigateur :
- Vous pouvez basculer temporairement sur **`Test Manuel`** (en haut à droite) pour actionner le moteur et le vérin à la souris et observer la réaction des capteurs.

La partie mini-usine web de l'atelier tourne maintenant. Cependant, il n'y a toujours pas de connexion avec openPLC.

## 2. Lancer OpenPLC Runtime v4 et configurer OpenPLC editor

Prérequis : **Docker Desktop** lancé + **OpenPLC Editor v4** installé sur Windows : https://autonomylogic.com/products/openplc.

Sur linux : **Docker engine** installé + OpenPLC Editor v4 installé.  
Pour installer OpenPLC Editor sur linux: 
1. Télécharger le .AppImage sur le site officiel (scroller plus bas et choisir Linux x64 dans other platforms) : https://autonomylogic.com/products/openplc
2. Rendez-le exécutable et lancez-le :
```bash
chmod +x OpenPLC*Editor*.AppImage
./OpenPLC*Editor*.AppImage
```

---

### Étape 1 - Lancer le conteneur docker du runtime openPLC

Ouvrez un nouveau terminal a la racine du projet et lancez :
```powershell
cd plc-openplc
docker compose up -d
```

Le Runtime écoute sur **`localhost:8443`** (pour recevoir vos programmes depuis OpenPLC Editor v4) et peut joindre le serveur Modbus de l'usine via **`host.docker.internal:5020`**.

Vérifiez que le conteneur tourne : 
```powershell
docker ps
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

Ensuite, il faut configurer la liaision modbus TCP :

Dans la barre latérale gauche d'OpenPLC Editor v4 (explorateur du projet), cliquez sur le bouton + en haut et sélectionnez Remote Device. Renseignez:

- Device name : UsineVirtuelle
- Protocol : Modbus

Cliquez sur create

Dans l'onglet UsineVirtuelle : 
- Transport : TCP/IP
- IP Address : host.docker.internal (cette adresse spéciale permet au conteneur Docker OpenPLC de joindre le port 5020 de votre Windows)
- Port : 5020
- Timeout : 1000 ms
- Slave ID : 1

Ensuite, dans la section IO tag Mapping plus bas, cliquez sur import et selectionnez le fichier UsineVirtuelle-io-groups.csv à la racine du dépot git.

Faites un ctrl + s puis dirigez-vous vers Device -> Configuration. Remplissez les champs : 
- Device : OpenPLC Runtime v4
- IP Address : localhost

Cliquez sur connect. On vous demande de vous login: Entrez admin dans le champ username et dans le champ password, puis cliquez sur login.

Dans la barre tout a gauche, cliquez sur l'icone de dossier avec une fleche vers le bas, puis faite Clean build and upload.

Lorsque la console affiche compilation complete, retournez dans votre navigateur sur localhost:3000

Si vous avez correctement fait ces étapes, vous devriez voir OpenPLC Connecté (:5020 · Polling actif) en haut de la page et le nombre de trames devrait augmenter rapidement. La lumiere jaune de la colonne lumineuse devrait aussi être allumée.

Vous etes maintenant pret a programmer le plc en Structured Text.

## 3. Exercices à compléter en Structured Text

(les exercices doivent etre suivis dans l'ordre)

### Exercice 1

Dans cet exercice, vous allez piloter la mise en service de base de la ligne :

1. **Mise en marche** : Lorsque l'opérateur clique sur le bouton MARCHE (`BTN_START`), la ligne passe en état « En Service » et continue de tourner même quand l'opérateur relâche le bouton.
2. **Arrêt normal** : Lorsque l'opérateur clique sur le bouton **ARRÊT** (`BTN_STOP`), la ligne s'arrête immédiatement. *(Priorité à l'arrêt : si quelqu'un appuie sur Marche et Arrêt en même temps, la ligne doit s'arrêter)*
3. **Sécurité de base Arrêt d'Urgence** : Si l'arret d'urgence n'est pas armé (`ESTOP_OK` vaut `FALSE`), la ligne ne doit ni démarrer ni rester en marche.
4. **Pilotage du moteur et des voyants** :
   - Tant que la ligne est « En Service », le moteur du tapis (`MOTOR_CONV`) tourne et la lumiere verte (`LIGHT_GREEN`) est allumé.
   - Lorsque la ligne est à l'arrêt (et que l'Arrêt d'Urgence est normal/armé), la lumiere orange (`LIGHT_YELLOW`) s'allume pour indiquer « Machine sous tension en attente ».

## 2. Les variables dont vous avez besoin

Vérifiez dans votre table des variables d'OpenPLC Editor v4 que vous avez bien :
- Les entrées : `BTN_START`, `BTN_STOP`, `ESTOP_OK`
- Les sorties : `MOTOR_CONV` , `LIGHT_GREEN` , `LIGHT_YELLOW` 
- Vous allez devoir ajouter une variable interne dans la table des variable qui mémorisera l'état de la ligne (en marche/en arret)
- Par exemple `LigneEnMarche` (type `BOOL`, location `Vide` valeur initiale `FALSE`)

*(Pourquoi utiliser cette variable pour gérer l'état de la ligne plutôt que simplement mettre le moteur `MOTOR_CONV` à true ou false ? Car il se peut que plus tard, on ait besoin de mettre en pause le tapis pendant 1 seconde le temps que le bras pousse une boite défectueuse, tout en gardant en mémoire que la ligne est toujours en marche. Séparer l'état de la ligne et la commande physique du moteur est une très bonne habitude d'automaticien.)*




