+++
title = "Structured Text"
weight = 2
+++

## Introduction à Structured Text

Le langage Structured Text (ST) a été développé par un comité d'experts internationaux au sein de la Commission électrotechnique internationale (CEI / IEC) dans le cadre de la [norme CEI 61131-3](https://fr.wikipedia.org/wiki/CEI_61131-3), en s'inspirant de langages informatiques comme Pascal et Ada. Il est l'un des 5 langages de programmation utilisés pour coder les PLC.

Le Structured Text est considéré comme un langage de haut niveau car :
- Il est loin du langage machine et des registres du processeur.
- Il utilise des structures évoluées : boucles (FOR, WHILE, REPEAT), conditions (IF, CASE), fonctions...

## Pourquoi avoir choisi le Structured Text ?

Comme mentionné plus haut, il y a 5 langages de programmation possibles pour programmer des automates industriels :

<table align="center">
  <tr>
    <td align="center" width="50%">
      <strong>Ladder Diagram</strong><br><br>
      <img src="../images/ladderDiagram.png" alt="schema ladder" width="120" height="100">
    </td>
    <td align="center" width="50%">
      <strong>Function Block Diagram</strong><br><br>
      <img src="../images/functionBlockDiagram.jpg" alt="schema function block diagram" width="140" height="100">
    </td>
  </tr>
  <tr>
    <td align="center">
      <strong>Sequential Function Chart</strong><br><br>
      <img src="../images/sequentialFunctionChart.png" alt="schema sequential function chart" width="100" height="120">
    </td>
    <td align="center">
      <strong>Instruction List</strong><br><br>
      <img src="../images/instructionList.png" alt="schema instruction list" width="120" height="100">
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <strong>Structured Text</strong><br><br>
      <img src="../images/structuredText.png" alt="schema structured text" width="120" height="100">
    </td>
  </tr>
</table>

---

### Pourquoi le Structured Text et pas un autre ?
- Car c'est le langage qui ressemble le plus à ce qu'on fait déjà en informatique, ce qui facilite l'apprentissage.
- Par simple préférence personnelle. C'est le langage qui m'inspirait le plus et que j'avais le plus envie d'apprendre.

## L'exécution dans un cycle

Contrairement à un programme classique en Python ou en Java qui s'exécute du début à la fin puis se termine, un programme ST est compilé pour tourner en boucle continue sur le PLC.

Il n'y a pas de garbage collector ni d'allocation mémoire dynamique libre comme dans certains autres langages, et les variables sont typées et allouées à l'avance. Cette rigueur permet une meilleure réactivité du PLC qui exécute le programme et elle est nécessaire dans un contexte d'usine où chaque fraction de seconde compte.

Autre point important : 
Le Structured Text est un langage compilé. Il n'y a donc pas de machine virtuelle pour faire l'exécution comme sur du Java ou du Python. Le programme est compilé en code machine natif qui sera exécuté directement par le processeur de l'automate.

## 1. La syntaxe

- Chaque instruction doit se terminer par un point-virgule `;`.
- Les commentaires s'écrivent entre `(*` et `*)` :
   (* Commentaire en Structured Text *)
* Affectation `:=` et comparaison `=` :
* Pour donner une valeur à une variable, on utilise **`:=`** (deux-points suivi de égal).
* Pour tester une égalité dans un `IF`, on utilise **`=`** (un seul égal), et **`<>`** pour « différent de ».
* Les booléens valent `TRUE` ou `FALSE`.



Exemple simple sur une pompe :

```iecst
PompeActive := TRUE;
CompteurLitres := CompteurLitres + 1;

IF CompteurLitres = 100 THEN
    PompeActive := FALSE;
END_IF;

```

## 2. Les variables

En ST, les variables doivent être déclarées avec un type fixe et leur valeur initiale dans un bloc comme ceci :

```iecst
VAR
    Marche      : BOOL := FALSE;
    Compteur    : INT := 0;
    Temperature : REAL := 20.5;
    Message     : STRING(80) := 'Pret';
    Delai       : TIME := T#5s;
END_VAR

```

**À noter : dans notre environnement, les variables sont déjà déclarées dans la table des variables d'OpenPLC Editor, donc pas besoin de les écrire dans un bloc.**

### Les types principaux :

Les types en ST ressemblent aux autres langages de programmation avec certaines nuances :

| Type | Description | Exemple de valeur |
| --- | --- | --- |
| `BOOL` | Booléen (1 bit) | `TRUE`, `FALSE` |
| `INT` / `DINT` | Entier signé 16 bits / 32 bits | `-500` |
| `UINT` / `UDINT` | Entier non signé 16 bits / 32 bits | `1000` |
| `REAL` / `LREAL` | Nombre à virgule flottante 32 bits / 64 bits | `3.5` |
| `TIME` | Durée | `T#500ms` |
| `STRING` / `USTRING` | Chaîne de caractères | `'Alarme pompe'` |

Les variantes DINT, UDINT, LREAL et USTRING servent à allouer le double de bits en mémoire. Par exemple, pour un INT, la valeur maximale serait 32 767 alors qu'elle serait de 2 147 483 647 pour un DINT.

Le REAL est similaire au FLOAT ou DOUBLE que vous connaissez bien pour les valeurs non entières.

Pour convertir un type numérique en un autre (vous en aurez besoin pour additionner un INT et un REAL par exemple) :

```iecst
VALEUR_CONVERTIE := INT_TO_REAL(VALEUR_EN_INT);

```

## 3. Les opérateurs logiques (`AND`, `OR`, `NOT`, `XOR`)

Beaucoup de sorties peuvent s'écrire directement sous forme d'équations booléennes :

* `AND` : ET logique (les deux conditions vraies --> `TRUE`)
* `OR` : OU logique (au moins une condition vraie --> `TRUE`)
* `NOT` : NON logique (inverse `TRUE` et `FALSE`)
* `XOR` : OU exclusif (une des 2 conditions vraie, mais pas les deux --> `TRUE`)
* Utilisez toujours des parenthèses `(...)` dès que vous mélangez `AND` et `OR`.

Exemple : on met en marche un ventilateur seulement si le mode auto est actif, qu'il fait chaud ET qu'il n'y a pas de panne :

```iecst
Ventilateur := (ModeAuto AND CapteurChaleur) AND (NOT Panne);

```

## 4. Les structures conditionnelles

### IF ... THEN ... ELSIF ... ELSE

Similaire à ce qu'on connaît déjà :

```iecst
IF NiveauEauHaut THEN
    VanneRemplissage := FALSE;
    VoyantPlein := TRUE;
ELSIF BoutonRemplir THEN
    VanneRemplissage := TRUE;
    VoyantPlein := FALSE;
ELSE
    VoyantPlein := FALSE;
END_IF;

```

> **ATTENTION** : Il faut se rappeler que si vous mettez `Sortie := TRUE;` à l'intérieur d'un `IF`, cette variable restera à `TRUE` aux cycles suivants tant qu'aucune autre ligne ne la remet à `FALSE`. Il faut toujours prévoir le cas qui réinitialise vos variables.

### CASE ... OF

```iecst
CASE nMode OF
    0:
        MODE := 'Arret';
    1:
        MODE := 'Manuel';
    2:
        MODE := 'Automatique';
    3..10:
        MODE := 'Maintenance';
    ELSE
        MODE := 'Inconnu';
END_CASE;

```

## 5. Les boucles (FOR, WHILE, REPEAT)

### Boucle FOR

Comme ce que vous connaissez déjà.

Faire la somme de 10 mesures dans un tableau :

```iecst
Somme := 0.0;
FOR i := 1 TO 10 DO
    Somme := Somme + Mesures[i];
END_FOR;

```

(Les boucles WHILE et REPEAT sont très peu utilisées en Structured Text et vous n'en aurez pas besoin pour faire l'atelier.)

## 6. L'auto-maintien

Imaginez une valve pour remplir une bouteille commandée par deux boutons-poussoirs `BtnMarche` et `BtnArret` :

* Quand l'opérateur clique sur `BtnMarche`, le signal vaut `TRUE` pendant une fraction de seconde, puis redevient `FALSE` dès qu'il lâche le bouton.
* Si vous écrivez `Valve := BtnMarche;`, la valve se refermerait dès que l'opérateur lâche le bouton.

Pour régler ce problème, on va vouloir créer une variable interne qui s'auto-maintient (ex. `MemoireValve : BOOL`).

```iecst
MemoireValve := (BtnMarche OR MemoireValve) AND (NOT BtnArret) AND SecuriteOk;

```

Ce qui se passe :

1. Au tout début, `MemoireValve` vaut `FALSE`.
2. L'opérateur appuie sur le bouton marche. Lors du cycle suivant, `BtnMarche` vaut `TRUE`. Si le bouton d'arrêt n'est pas touché et que l'arrêt d'urgence est armé, `MemoireValve` devient aussi `TRUE`.
3. Même si, dans les prochains cycles, on relâche le `BtnMarche` et qu'il redevient `FALSE`, `MemoireValve` reste `TRUE` puisque la condition précise `(BtnMarche OR MemoireValve)`. La variable s'auto-maintient.

## 7. Blocs standards : Temporisateurs, Compteurs et Fronts

### Le bloc TON (Timer On-Delay)

Pour mesurer une durée dans un PLC (par exemple : « la porte de garage met plus de 4 secondes à se fermer, donc elle est coincée »), on déclare dans la table des variables un bloc fonctionnel de type **`TON`**, par exemple `TimerPorte` de type `TON`.

À chaque cycle, on appelle ce timer en lui passant :

* `IN` : la condition booléenne à surveiller (tant que `IN` reste à `TRUE`, le timer avance ; dès que `IN` repasse à `FALSE`, le chronomètre revient à `0`).
* `PT` (Preset Time) : la durée cible au format `T#3s` (3 secondes) ou `T#500ms` (500 millisecondes).

Pour lire sa sortie :

* `TimerPorte.Q` devient `TRUE` seulement lorsque la condition `IN` est restée `TRUE` pendant toute la durée du `PT`.

Exemple d'utilisation :

```iecst
TimerBlocagePorte(
    IN := MoteurPorteActif AND (NOT CapteurPorteFermee),
    PT := T#4s
);

IF TimerBlocagePorte.Q THEN
    DefautPorteCoincee := TRUE;
END_IF;

```

### Front montant `R_TRIG`

Ce bloc est utile si vous avez besoin d'exécuter du code une seule fois dans un seul cycle lorsqu'une condition devient `TRUE`.

Par exemple, vous voulez compter le nombre de voitures qui entrent dans un stationnement. Imaginez que vous avez un capteur laser qui s'active quand une voiture passe devant. Même si la voiture passe en 1 seconde, le capteur reste à `TRUE` pendant 50 cycles de 20 ms.

On ne peut donc pas écrire `NbVoitures := NbVoitures + 1;` dans un `IF CapteurVoiture THEN` car 1 voiture compterait pour 50.

La solution avec `R_TRIG` :

```iecst
(* FrontVoiture.Q ne vaut TRUE que pendant UN cycle de 20 ms à l'arrivée de la voiture *)
FrontVoiture(CLK := CapteurVoiture);

IF FrontVoiture.Q THEN
    NbVoitures := NbVoitures + 1;
END_IF;

```

### Compteur standard `CTU`

Ce bloc utilise le même principe de front montant que le `R_TRIG`, sauf qu'il sert aussi à compter.

Voici comment il s'utilise :

```iecst
CompteurParking(
    CU := CapteurVoiture,      (* Incrémente de +1 uniquement sur front montant 0 -> 1 *)
    R  := BoutonRemiseAZero,   (* Remet le compteur à 0 quand R = TRUE *)
    PV := 300                  (* Lorsque ce seuil est atteint par le compteur, CompteurParking.Q devient TRUE *)
);

(* On copie la valeur courante CV (Current Value) vers notre sortie d'affichage *)
AffichageParking := CompteurParking.CV;

```

## Note finale

Vous avez maintenant toutes les cartes en main pour programmer le PLC et diriger l'usine virtuelle de l'atelier. Ces notions constituent la base de Structured Text. Il y a encore d'autres notions plus avancées à connaître pour vraiment maîtriser la programmation des PLC, notamment :

* Les POU (Program Organization Units)
* Les types de données personnalisés (DUT)
* L'orienté objet (oui, les versions modernes de ST supportent l'orienté objet)

Si le sujet vous intéresse, nous vous invitons à poursuivre votre apprentissage en faisant vos propres recherches.

[Lien vers l'atelier](atelier.md)

[Lien vers les ressources (lexique, sources)](notes_de_cours.md#lexique)