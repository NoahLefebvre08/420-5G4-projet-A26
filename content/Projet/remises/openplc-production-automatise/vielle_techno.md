+++
title = "Veille technologique"
weight = 1
+++



### 1. Premiers prompts et la reponse obtunu 

Model Utiliser : Gemini Neon 4.

Promt Initial :  `c'est quoi un plc. Cite les sources.`

Reponse : 

>Un PLC (Programmable Logic Controller), appelé en français automate programmable industriel (API), est un ordinateur électronique robuste conçu pour automatiser et contrôler des machines ou des procédés industriels en temps réel (Wikipédia, boTec). Contrairement à un ordinateur classique, il ne possède généralement ni clavier ni écran et est fabriqué pour résister aux environnements difficiles comme les températures extrêmes, l'humidité, les vibrations et le bruit électrique (IP Systèmes)
>Apparu en 1969 avec le modèle Modicon 084 pour remplacer les systèmes à relais câblés chez General Motors (Proax), un PLC repose sur trois éléments principaux — une unité centrale (CPU) dotée d'une mémoire non volatile, des modules d'entrées/sorties et des interfaces de communication — et exécute en boucle un cycle très rapide (WEG France, Proax) :

>    Lecture des entrées : il reçoit les signaux envoyés par des capteurs ou des interrupteurs (température, pression, présence d'un objet, bouton marche/arrêt) (WEG France, OnLogic).

 >   Traitement du programme : le processeur analyse ces données selon la logique programmée en mémoire (WEG France).

>    Écriture des sorties : il transmet des commandes aux actionneurs (démarrer un moteur, ouvrir une vanne, activer un bras robotisé) (WEG France).

>On retrouve des PLC aussi bien sur les chaînes de production, dans le traitement de l'eau ou l'agroalimentaire que dans des équipements du quotidien comme les ascenseurs et les feux de circulation (WEG France, IP Systèmes).

>Selon le contexte, le sigle PLC peut aussi désigner d'autres réalités, notamment le Parti libéral du Canada, les Producteurs laitiers du Canada, une Public Limited Company (société ouverte au Royaume-Uni ou en Irlande) ou encore le Power Line Carrier (courants porteurs en ligne) (Wikipédia). Si tu pensais à l'un de ces autres sens, précise-le-moi et je détaillerai celui-là
>

{{% expand title = "Autre Prompts de recherche"%}}

#### Pour la veille technologique on a fait d'autre promt pour vriament avoir une bonne idee des avantages et desavantages de faire les recherches sur un lmm au lieux de faire une simple recherche sur un moteur de recherche

Promt (Gemini Neon 4) : `C'est quoi un openPcl et a quoi sa sert.` 

Reponses : 

>
>En supposant que tu parles d'OpenPLC, il s'agit d'une plateforme logicielle open source qui permet de créer et de programmer un automate programmable industriel (PLC) conforme à la norme internationale IEC 61131-3 (Industrial Monitor Direct, Design News). Contrairement aux automates traditionnels souvent liés à un logiciel et un matériel propriétaires, OpenPLC est indépendant du matériel et son code source est ouvert (Autonomy / OpenPLC).
>La plateforme comprend un éditeur (OpenPLC Editor), un compilateur et un environnement d'exécution (runtime), et prend en charge les cinq langages standards d'automatisation industrielle : Ladder (LD), texte structuré (ST), blocs fonctionnels (FBD), liste d'instructions (IL) et SFC (Industrial Monitor Direct, Misterelec).

>À quoi ça sert ?
>Transformer du matériel abordable en PLC : il permet d'exécuter de la logique d'automatisation industrielle sur des cartes courantes et peu coûteuses comme Arduino, ESP32, ESP8266, Raspberry Pi, ou encore sur des ordinateurs et serveurs industriels (Design News, Autonomy / OpenPLC).

>Apprendre et enseigner l'automatisation : comme l'éditeur est gratuit et fonctionne sur du matériel accessible, il est largement utilisé par les étudiants et les universités pour s'exercer à la programmation PLC et au débogage en temps réel sans acheter d'automate industriel coûteux (Industrial Monitor Direct, Misterelec).

>Recherche en cybersécurité industrielle : grâce à son code source ouvert, les chercheurs s'en servent pour tester la sécurité des systèmes industriels (ICS/SCADA), simuler des attaques et concevoir des défenses (Industrial Monitor Direct, Autonomy / OpenPLC).

>Projets d'automatisation personnalisés : il permet de prototyper ou de déployer des systèmes de contrôle sur mesure (domotique avancée, irrigation, petites machines ou lignes de production) sans dépendre d'un seul fabricant (Autonomy / OpenPLC).
>




{{% /expand %}}



### 2. Audit des citations/comparaison critique de la recherche avec LLM VS Moteur de recherche.



## (Cette partie est a la fin de la page)
### Citations des sources 
