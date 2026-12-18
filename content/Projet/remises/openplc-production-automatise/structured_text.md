+++
title = "Structured Text"
weight = 2
+++

## Introduction à Structured Text

Le langage Structured Text (ST) a été développé par un comité d'experts internationaux au sein de la Commission électrotechnique internationale (CEI / IEC) dans le cadre de la [norme CEI 61131-3](https://fr.wikipedia.org/wiki/CEI_61131-3), en s'inspirant de langages informatiques comme Pascal et Ada. Il est l'un des 5 languages de programmation utilisé pour coder les plcs.

Le structured text est considéré un language de haut niveau car: 
- Il est loin du language machine et des registres du processeur.
- Il utilise des structures évoluées : Boucles (FOR, WHILE, REPEAT), conditions (IF, CASE), fonctions...

## Pourquoi avoir choisi le structured text ?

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

### Pourquoi le structured text et pas un autre ?
- Car c'est le language qui ressemble le plus a ce quon fait deja en informatique, ce qui facilite l'apprentissage.
- Par simple préférence personelle. C'est le language qui m'inspirait le plus et que j'avait le plus envie d'apprendre.

## L'execution dans un cycle

Contrairement à un programme classique en Python ou en Java qui s'exécute du début à la fin puis se termine, un programme ST est compilé pour tourner en boucle continue sur le PLC.

Il n'y a pas de garbage collector ni d'allocation mémoire dynamique libre comme dans certains autre languages et les variables sont typés et allouées à l'avance. Cette rigueur permet une meilleur réactivité du plc qui éxécute le programme et elle est nécéssaire dans un contexte d'usine ou chaque fraction de seconde compte.

Autre point important : 
Le Structured Text est un language compilé. Il n'y a donc pas de machine virtuelle pour faire l'éxécution comme sur du Java ou du Python. Le programme est compilé en code machine natif qui sera éxécuté directemet par le processeur de l'automate.

## 1. La syntaxe

- Chaque instruction doit se terminer par un point-virgule `;`.
- Les commentaires s'écrivent entre `(*` et `*)` :
   ```iecst
   (*Commentaire en Structured Text *)
   ```
- Affectation `:=` et Comparaison `=` :
   - Pour donner une valeur à une variable, on utilise **` := `** (deux-points suivi de égal).
   - Pour tester une égalité dans un `IF`, on utilise **` = `** (un seul égal), et **` <> `** pour "différent de".
   - Les booléens valent `TRUE` ou `FALSE`.

Exemple simple sur une pompe : 
```iecst
PompeActive := TRUE;
CompteurLitres := CompteurLitres + 1;

IF CompteurLitres = 100 THEN
    PompeActive := FALSE;
END_IF;
```

## 2. Les variables

En ST, les variables doivent être déclarée avec un type fixe et leur valeur initiale dans un bloc comme ceci : 
```iecst
VAR
    Marche      : BOOL := FALSE;
    Compteur    : INT := 0;
    Temperature : REAL := 20.5;
    Message     : STRING(80) := 'Pret';
    Delai       : TIME := T#5s;
END_VAR
```

**À noter : dans notre environnement, les variables sont déja déclarée dans la table des variables de openPLC Editor, donc pas besoin de les écrire dans un bloc.**

### Les types principaux :

Les types en ST ressemblent aux autres languages de programmation avec certaines nuances : 

| Type | Description | Exemple de valeur |
| --- | --- | --- |
| `BOOL` | Booléen (1 bit) | `TRUE`, `FALSE` |
| `INT` / `DINT` | Entier signé 16 bits / 32 bits | `-500` |
| `UINT` / `UDINT` | Entier non signé 16 bits / 32 bits | `1000` |
| `REAL` / `LREAL` | Nombre à virgule flottante 32 bits / 64 bits | `3.5` |
| `TIME` | Durée | `T#500ms` |
| `STRING` / `USTRING` | Chaîne de caractères | `'Alarme pompe'` |

Les variantes DINT, UDINT, LREAL et USTRING servent à allouer le double de bits en mémoire. Par example pour un INT, la valeur maximale serait 32,767 alors qu'elle serait de 2,147,483,647 pour un DINT.

Le REAL est similaire au FLOAT ou DOUBLE que vous connaissez bien pour les valeurs non entières.

Pour convertir un type numérique à un autre (vous en aurez besoin pour additionner un INT et un REAL par exemple): 

VALEUR_CONVERTIE := INT_TO_REAL(VALEUR_EN_INT);

## 3. Les opérateurs logiques (`AND`, `OR`, `NOT`, `XOR`)

Beaucoup de sorties peuvent s'écrire directement sous forme d'équations booléennes :

- `AND` : ET logique (les deux conditions vraies --> `TRUE`)
- `OR` : OU logique (au moins une condition vraie --> `TRUE`)
- `NOT` : NON logique (inverse `TRUE` et `FALSE`)
- `XOR` : OU exclusif (une des 2 conditions vrai mais pas les deux --> `TRUE`)
- Utilisez toujours des parenthèses `(...)` dès que vous mélangez `AND` et `OR`.

Exemple : on met en marche un ventilateur seulement si le mode auto est actif et qu'il fait chaud ET qu'il n'y a pas de panne : 
```iecst
Ventilateur := (ModeAuto AND CapteurChaleur) AND (NOT Panne);
```

## 4. Les structures conditionnelles

### IF ... THEN ... ELSIF ... ELSE

Similaire à ce qu'on connait déja : 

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

> **ATTENTION** : Il faut se rappeler que si vous mettez `Sortie := TRUE;` à l'intérieur d'un `IF`, cette variable restera à `TRUE` aux cycles suivants tant qu'aucune autre ligne ne la remet à `FALSE`. Il faut toujours prévoir le cas qui reinitialise vos variables.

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

## Boucles (FOR, WHILE, REPEAT)

### Boucle FOR
Comme ce que vous connaissez déja.

Faire la somme de 10 mesures dans un tableau :
```iecst
rSomme := 0.0;
FOR i := 1 TO 10 DO
    rSomme := rSomme + arMesures[i];
END_FOR;
```

## l'Auto-Maintien

Imaginez une valve pour remplir une bouteille commandée par deux boutons poussoirs `BtnMarche` et `BtnArret` :
- Quand l'opérateur clique sur `BtnMarche`, le signal vaut `TRUE` pendant une fraction de seconde, puis redevient `FALSE` dès qu'il lâche le bouton.
- Si vous écriviez `Valve := BpMarche;`, la valve se refermerait dès que l'opérateur lache le bouton.

Pour régler ce problème, on va vouloir creer une variable interne qui s'auto-maintient. (ex. `MemoireValve : BOOL`)

```iecst
MemoireValve := (BpMarche OR MemoireValve) AND (NOT BtnArret) AND SecuriteOk;
```



