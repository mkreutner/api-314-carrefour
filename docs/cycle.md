# Cycle du mode auto

## 1. Objet

Ce document décrit le cycle que le carrefour enchaîne tout seul en mode auto : les phases, leur ordre et leurs durées.

Les modes, le sélecteur, les défauts et le démarrage sont décrits dans [`modes.md`](modes.md).

Chaque règle porte la même étiquette que dans `modes.md` : **(IISR)** quand elle vient de l'instruction interministérielle sur la signalisation routière, **(choix)** quand elle vient du projet.

## 2. Le carrefour

Intersection de deux routes. On roule à droite.

```
                             :    |    :
                             :    |    :
                        (F1) : V1 |    : (F2)
-----------------------------+    |    +---------------------------
                                  |      V2
----------------------------------+--------------------------------
                          V3      |
-----------------------------+    |    +---------------------------
                        (F3) :    | V4 : (F4)
                             :    |    :
```

Les traits `|` et `---` du milieu sont les axes des deux routes.

Par convention, le nord est en haut du schéma. Cette convention sert seulement à nommer les directions.

| Voie | Vient du | Roule vers le | Son feu | Position du feu |
|---|---|---|---|---|
| V1 | Nord | Sud | F1 | Coin nord-ouest |
| V2 | Est | Ouest | F2 | Coin nord-est |
| V3 | Ouest | Est | F3 | Coin sud-ouest |
| V4 | Sud | Nord | F4 | Coin sud-est |

Chaque feu est placé à droite de sa voie, juste avant le carrefour.

## 3. Les phases

Le carrefour fonctionne à deux phases. (choix)

| Phase | Axe | Voies au vert | Feux au vert |
|---|---|---|---|
| 1 | Nord-sud | V1 et V4 | F1 et F4 |
| 2 | Est-ouest | V2 et V3 | F2 et F3 |

Deux voies d'un même axe se font face sur la même route : elles ne se coupent pas en allant tout droit.

La phase 1 est la "première phase" citée dans `modes.md` : c'est par elle que le cycle commence après un tout rouge.

## 4. Le cycle

Le cycle est à temps fixes : chaque étape dure un temps réglé d'avance. (choix)

| Étape | F1 et F4 | F2 et F3 | Durée | Étiquette |
|---|---|---|---|---|
| 1 | Vert | Rouge | 20 s | (choix) |
| 2 | Jaune fixe | Rouge | 3 s | (IISR, art. 110 C.1) |
| 3 | Rouge | Rouge | 2 s | (choix), calcul selon IISR, art. 110 C.2 |
| 4 | Rouge | Vert | 20 s | (choix) |
| 5 | Rouge | Jaune fixe | 3 s | (IISR, art. 110 C.1) |
| 6 | Rouge | Rouge | 2 s | (choix), calcul selon IISR, art. 110 C.2 |

Durée totale du cycle : 50 s. Après l'étape 6, le cycle reprend à l'étape 1.

Les étapes 3 et 6 sont les rouges de dégagement : tous les feux sont au rouge, le temps que le carrefour se vide.

### Chronogramme

V = vert, J = jaune fixe, R = rouge.

| Étape | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| Durée | 20 s | 3 s | 2 s | 20 s | 3 s | 2 s |
| Début | 0 s | 20 s | 23 s | 25 s | 45 s | 48 s |
| F1 | V | J | R | R | R | R |
| F4 | V | J | R | R | R | R |
| F2 | R | R | R | V | J | R |
| F3 | R | R | R | V | J | R |

À aucun moment deux feux d'axes différents ne sont au vert ou au jaune en même temps.

## 5. Paramètres

Toutes les durées du projet sont des paramètres réglables. Aucune ne doit être écrite en dur dans le code. (choix)

Ce tableau est la référence unique pour les durées, y compris celles qui servent aux modes décrits dans `modes.md`.

### Cycle

| Paramètre | Valeur par défaut | Borne | Étiquette |
|---|---|---|---|
| Vert de l'axe nord-sud | 20 s | Minimum 6 s (IISR, art. 110 C.1) | (choix) |
| Vert de l'axe est-ouest | 20 s | Minimum 6 s (IISR, art. 110 C.1) | (choix) |
| Jaune fixe | 3 s | 3 s en agglomération, 5 s hors agglomération | (IISR, art. 110 C.1) |
| Rouge de dégagement | 2 s | Calculé : distance à dégager divisée par 10 m/s | (choix) |

### Modes

| Paramètre | Valeur par défaut | Sert à | Étiquette |
|---|---|---|---|
| Tout rouge avant reprise | 5 s | Toute reprise du cycle auto après un jaune clignotant | (choix) |
| Jaune clignotant de démarrage | 10 s | Mise sous tension de l'automate | (choix) |
| Stabilité du sélecteur | 1 s | Temps pendant lequel une position doit rester stable pour être prise en compte | (choix) |
| Clignotement, temps allumé | 1 s | Jaune clignotant | (IISR, art. 109-3) |
| Clignotement, temps éteint | 1 s | Jaune clignotant | (IISR, art. 109-3) |

### Batterie

| Paramètre | Valeur par défaut | Étiquette |
|---|---|---|
| Durée sur batterie avant le passage en dégradé | À préciser | (choix) |
| Tension basse de la batterie | À préciser | (choix) |

Ces deux seuils attendent le choix de la batterie.

## 6. Contrôle par rapport à l'IISR

| Règle | Article | Valeur du cycle | Verdict |
|---|---|---|---|
| Vert minimum : 6 s | 110 C.1 | 20 s | Respecté |
| Jaune fixe : 3 s en agglomération | 110 C.1 | 3 s | Respecté |
| Attente maximale : 120 s | 110 C.3 | 30 s au pire | Respecté |

L'attente au pire est celle d'un usager qui arrive à l'instant où son feu passe au jaune : il attend les étapes 2 à 6, soit 3 + 2 + 20 + 3 + 2 = 30 s.

Le texte a été lu par l'intermédiaire d'un résumé, pas mot à mot. Les numéros d'articles sont à contrôler sur le texte avant de s'appuyer dessus.

## 7. Hypothèses

Le carrefour est inventé. Ces hypothèses fixent ce que le schéma ne dit pas.

| Hypothèse | Conséquence |
|---|---|
| Le carrefour est en agglomération | Jaune fixe de 3 s |
| La distance à dégager est de 20 m | Rouge de dégagement de 2 s : 20 m à 10 m/s |
| Les deux axes ont la même importance | Même durée de vert sur les deux axes |

Ce que ce document ne traite pas : les mouvements tournants. Un véhicule qui tourne à gauche coupe la voie d'en face, qui a le vert en même temps que lui. Ce conflit est réglé par le code de la route (céder le passage), pas par les feux.

## 8. Évolutions prévues

| Évolution | Ce que ça change |
|---|---|
| Capteurs de présence | Les durées de vert deviennent variables, entre un minimum et un maximum. Une voie vide peut être écourtée |
| Piétons | Des signaux piétons sur chaque traversée. Les durées se calculent alors avec 1 m/s (IISR, art. 110 C.2) |

Le cycle à temps fixes est construit d'abord. Il est pensé pour que ses durées puissent devenir variables sans tout réécrire.
