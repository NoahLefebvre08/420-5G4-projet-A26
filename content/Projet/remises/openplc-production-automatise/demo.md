+++
title = "demo"
weight = 2
+++


# Demo - Les plc + OpenPlc 


## Les plc (programmable logic controller)


### Introduction :









<img src="SchemaPlc1.png" onerror="this.onerror=null;this.src='../SchemaPlc1.png';" alt="Du contrôle simple à l'automatisation complexe avec un PLC" style="max-width: 100%; height: auto; border-radius: 8px;">

<img src="plc1.jpg" onerror="this.onerror=null;this.src='../plc1.jpg';" alt="Un Plc" style="max-width: 100%; height: auto; border-radius: 8px;">



### Cycle de scrutation

<img src="cycleDeScrutation.png" onerror="this.onerror=null;this.src='../cycleDeScrutation.png';" alt="Cycle de Scrutation" style="max-width: 100%; height: auto; border-radius: 8px;">



### 5 languages de programmation des plcs :

- Ladder diagram

- Function block diagram

- Sequential Function Chart

- Instruction List

- Structured Text



### Exemple de Structured Text :

```
LIGNE_EN_MARCHE := (LIGNE_EN_MARCHE OR BTN_START) AND (NOT BTN_STOP) AND ESTOP_OK;
MOTOR_CONV := LIGNE_EN_MARCHE;
LIGHT_GREEN := LIGNE_EN_MARCHE;
LIGHT_YELLOW := NOT LIGNE_EN_MARCHE AND ESTOP_OK;
```



### Open Plc (Text editor + RunTime)

<img src="openPlc.png" onerror="this.onerror=null;this.src='../openPlc.png';" alt="Du contrôle simple à l'automatisation complexe avec un PLC" style="max-width: 100%; height: auto; border-radius: 8px;">

### Démonstration atelier


