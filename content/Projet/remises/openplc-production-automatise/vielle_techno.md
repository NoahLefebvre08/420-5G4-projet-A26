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

Promt (GPT-6) : `C'est quoi un openPcl et a quoi sa sert.` 

Reponses : 

Qu'est-ce qu'un PLC ?
Un PLC (Programmable Logic Controller), appelé en français API (Automate Programmable Industriel), est un ordinateur industriel conçu pour automatiser et contrôler des machines, des équipements et des procédés industriels.

En termes simples, c'est le « cerveau » d'une machine automatisée.

Il reçoit des informations provenant de capteurs, les analyse selon un programme informatique et commande ensuite des équipements comme des moteurs, des pompes, des valves ou des convoyeurs.
1. Comment fonctionne un PLC ?
Un PLC fonctionne principalement en trois étapes :

1. Entrées (Inputs)

Le PLC reçoit des informations provenant des capteurs et des boutons.

2. Traitement (Processing)

Le PLC exécute son programme et décide quelles actions effectuer.

3. Sorties (Outputs)

Le PLC commande les moteurs, les lumières, les valves et les autres équipements.

Ce cycle se répète continuellement, permettant au PLC de réagir aux changements dans le système.

2. Exemple concret : un convoyeur automatique

Imagine une usine qui transporte des boîtes sur un convoyeur.
1. Un capteur détecte qu'une boîte arrive.
2. Le PLC reçoit le signal du capteur.
3. Le PLC vérifie son programme.
4. Il active le moteur du convoyeur.
5. Lorsqu'un autre capteur détecte la boîte à destination, le PLC arrête le moteur.
Tout cela se fait automatiquement, sans intervention humaine constante.
3. Les principaux composants d'un PLC

| Composant                  | Fonction                                                                                                                                                                                                   |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CPU |    Exécute le programme et prend les décisions |
| Inputs | Reçoivent les signaux des capteurs  |
| Outputs | Commandent les équipements |
| Power Supply | Fournit l'alimentation électrique |
| Communication Module | Permet de communiquer avec d'autres équipements |

4. Avec quels langages programme-t-on un PLC ?
Les principaux langages utilisés sont :
- Ladder Logic (LD) : ressemble à un circuit électrique avec des relais.
- Structured Text (ST) : ressemble à un langage informatique comme Pascal.
- Function Block Diagram (FBD) : utilise des blocs reliés entre eux.

5. Où retrouve-t-on les PLC ?
- Usines automobiles
- Lignes d'embouteillage
- Systèmes de ventilation (HVAC)
- Ascenseurs
- Stations de pompage
- Convoyeurs industriels
- Systèmes de traitement de l'eau

6. Exemples de fabricants populaires

Siemens
SIMATIC S7-1200 / S7-1500
Allen-Bradley
CompactLogix / ControlLogix
Schneider Electric
Modicon
Mitsubishi Electric
MELSEC

Sources et références
Voici les sources techniques utilisées pour cette explication :
1. NIST (National Institute of Standards and Technology) — Définition officielle d'un PLC et de ses fonctions. NIST – Programmable Logic Controller.
2. Rockwell Automation — Fonctionnement, applications et programmation des automates industriels. Rockwell Automation – Automates programmables.
3. Eaton — Explication du cycle de fonctionnement d'un PLC et de ses composants. Understanding Programmable Logic Controllers.

À retenir : un PLC est un ordinateur industriel qui permet à une machine de prendre des décisions et d'effectuer des actions automatiquement à partir d'un programme.

Si tu souhaites apprendre l'automatisation industrielle, comprendre les PLC est l'une des meilleures bases à acquérir.

{{% /expand %}}



### 2. Audit des citations/comparaison critique de la recherche avec LLM VS Moteur de recherche.

Pour obtenir des informations générales sur les PLCs, une recherche google renvoi des pages qui contiennent beaucoup plus de détails que la réponse fourni par les llms. Ex. : https://fr.wikipedia.org/wiki/Automate_programmable_industriel. Les llms ont tendance à résumer l'information, ce qui peut faire que la réponse semble incomplète ou qu'elle manque de profondeur. Cependant, les llms sont plus efficace pour avoir une idée d'ensemble du sujet et facilitent grandement la compréhension. Dans certains cas, ils fournissent même des exemples avec des images pour rendre le sujet encore plus clair. (Exemple: la reponse de GPT-6 plus haut). Après avoir questionné chatGPT, on se rend compte que l'exemple qu'il a donné ne vient d'aucun site internet cité dans ses sources. Il faut donc faire attention avec des exemples générés par les llms, car ils pourraient utiliser occasionnellement des informations fausse ou non vérifiés.

Autrement, si on compare deux modele different de llm donc dans cette exemple gemeni neon 4 et chat gpt 6 , on peux constater que le model plus puissant donne une reponse relativement plus courte en donnant un resumer plus claire et demande ensuite une precision afin de s'aligner et etre plus eclerer par la suite. Au contraire, chat gpt donne une reponses tres longue en donnant tout plein d'explications sur plusieurs aspect du sujet initial comme dans notre exemple se qui a mon avis donne un impressions de nous saturer d'informations lorsque tu commence par la.



#### 2.1 Force et faiblesse des recherches avec llm VS Avec moteur de recherche.

#### Recherche avec llm (Modle plus puissant : Gemini Neon 4) 

Forcess : 

- Reponse courte et claire.
- citation utile et pertinente.
- Donne des infomations nouvelles qui favorise la comprension
- Peut donner une reponse personalises sur le sujet si l'utilisateur veux une explication ou une informations precise.

Faiblesses :

- Resume en grande partie certains site web.
- utilise plus de resource afin d'effecture la recherche.
- A besoin d'informations supplementaire afin de donner une reponse plus precise


#### Recherche avec un llm (Modele moins puissant : ChatGPT 6)

Forces : 

- Est capables de donnees une quantite enorme d'informations.
- Peut generer des images pour favoriser la comprension.
- Peut donner une reponse personalises sur le sujet si l'utilisateur veux une explication ou une informations precise.

Faiblesses :

- La meme force qui donne la capaciter de donner beaucoup d'informations pour aussi dans certaines situation etre une faiblesse en donnant des trop grandes reponses qui peut melanger des personnes qui ne sont pas familier avec les sujer.


#### Recherche avec le moteur de recherche.

Force : 

- Donne des site web connu et pertinent sur le sujet. 
- Prend moins de resources 
- Donne un grand catalogue d'informations qui est moins saturante car il sont dans les sites web qui peuvent etre consulte un apres lautre et pas forcement tout d'un coup comme avec les llm.


Faiblesse : 

- Peux donnez des informations moins pertinente dependament des cites web affichez.

- Demande plus de temps pour trouver les informations.

- ne peux pas repondre a une questions precise que l'utilisateur demande sur le sujet.




### 3. Source pivot.

Lors du premier prompt donnez a gemini pour la recherche initial, certaines sources on ete citez plusieurs fois dans la reponses du llms.
Dans ces sources, il y a notament le site web : https://wegfrance.news/plc-ou-automates-programmables-industriels-comprendre-leur-role-et-leur-fonctionnement/ qui est de loin la source qui a ete utilisee le plus au point au une grande partie de la reponse du llm est un copier du site web de reference.







### Citations des sources 

- https://fr.wikipedia.org/wiki/Automate_programmable_industriel
- https://botec.com/fr/glossary/automate-programmable-industriel-plc/
- https://www.ip-systemes.com/details-qu+est+ce+qu+un+automate+programmable+industriel+-772.html
- https://proax.ca/fr/blog/post/what-is-plc
- https://wegfrance.news/plc-ou-automates-programmables-industriels-comprendre-leur-role-et-leur-fonctionnement/
- https://www.onlogic.com/fr/blog/qu-est-ce-qu-un-plc-comment-ca-marche/



### Autres sources 

- 
- 
- 
- 

