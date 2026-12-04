+++
title = "Atelier"
weight = 3
+++

{{% expand title = "Plan de structure de l'atelier OpenPLC "%}}

## 1. Structure de l'usine virtuelle

| Rôle | Outil gratuit (Open Source) | Comment ça s'intègre dans le projet |
| :--- | :--- | :--- |
| **1. L'IDE de programmation** | **OpenPLC Editor** | Logiciel gratuit (Linux, Windows, macOS) installé sur le poste de l'étudiant pour écrire la logique en *Structured Text*  et exporter le fichier `.st`. |
| **2. L'automate virtuel (PLC)** | **OpenPLC Runtime** | Image Docker officielle qui exécute le programme compilé en boucle (cycle de scan) et expose ses entrées/sorties sur le réseau via **Modbus TCP** (port `502`). |
| **3. L'usine virtuelle** | **Simulateur Python + Interface Web** *(ou **FUXA**)* | Conteneur Docker qui simule la physique de la machine (convoyeur, capteurs, vérins, température) et lit/écrit dans OpenPLC via Modbus TCP. |

---

## 2. Architecture de l'usine virtuelle

###  Usine animée en Web (`Python` + `HTML5 Canvas/JS`) — 

* **Côté backend (`Python` + `pymodbus`) :** Une boucle tourne toutes les 20 ms. Elle fait avancer des boîtes ou des bouteilles sur un convoyeur virtuel, calcule la température d'un four ou le niveau d'un réservoir, envoie l'état des capteurs à OpenPLC via Modbus TCP, et lit en retour les ordres de l'automate (démarrer le moteur, pousser le vérin d'éjection, allumer l'alarme).
* **Côté visuel (Navigateur sur `localhost:8000`) :** Une page web reliée en WebSocket affiche le convoyeur animé en temps réel (en HTML5 Canvas ou SVG), avec des boutons permettant de provoquer des pannes en direct (ex. : *« Envoyer une pièce défectueuse »*, *« Simuler une surchauffe »*, *« Bloquer un capteur »*).
* **Avantage pour le labo :** Tout tient dans un seul `docker compose up`. L'étudiant ouvre simplement son navigateur pour voir son code automate piloter l'usine en direct.


{{% /expand %}}