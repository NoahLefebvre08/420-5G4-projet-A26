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

## 2. Lancer OpenPLC Runtime v4

Prérequis : **Docker Desktop** lancé + **OpenPLC Editor v4** installé sur Windows (`https://autonomylogic.com/products/openplc`).

Sur linux : **Docker** installé + OpenPLC Editor v4 installé.  
Pour installer OpenPLC Editor sur linux: 
1. Télécharger le .AppImage sur le site officiel (scroller plus bas et choisir Linux x64 dans other platforms) : https://autonomylogic.com/products/openplc
2. Rendez-le exécutable et lancez-le :
```bash
chmod +x OpenPLC*Editor*.AppImage
./OpenPLC*Editor*.AppImage
```

Ouvrez un nouveau terminal a la racine du projet et lancez :

```powershell
cd plc-openplc
docker compose up -d
```

Le Runtime écoute sur **`localhost:8443`** (pour recevoir vos programmes depuis OpenPLC Editor v4) et peut joindre le serveur Modbus de l'usine via **`host.docker.internal:5020`**.