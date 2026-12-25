# Architecture d'API-314

## 1. Objet

Ce document décrit comment l'automate est construit : ses couches, son cycle de scrutation, et la frontière entre la logique et le matériel.

Ce que fait le carrefour est décrit ailleurs : les modes dans [`modes.md`](modes.md), le cycle et les durées dans [`cycle.md`](cycle.md).

Aucun code n'existe encore. Ce document est le plan à suivre.

## 2. Décisions de départ

| Décision | Choix | Raison |
|---|---|---|
| Fabriquer ou utiliser | API-314 est un automate fait maison : son moteur est écrit dans le projet | Comprendre comment un API fonctionne à l'intérieur |
| Langage | Fortran pour tout l'automate, avec une fine couche C pour le matériel | Le Fortran porte la logique. Le C est nécessaire pour les broches, l'attente fine et le chien de garde |
| Ordre de construction | Simulation d'abord, matériel ensuite | Rien à acheter pour commencer. Les cas de défaut sont faciles à provoquer |

Évolution envisagée, hors de ce projet : un environnement IEC 61131-3 existant (OpenPLC par exemple) pour des sujets plus complexes.

## 3. Les trois couches

```
+--------------------------------------------------+
|  3. Programme du carrefour            (Fortran)  |
|     modes, cycle, défauts : le grafcet           |
+--------------------------------------------------+
|  2. Moteur de l'automate              (Fortran)  |
|     cycle de scrutation, temporisations,         |
|     horloge globale, chien de garde              |
+--------------------------------------------------+
|  1. Interface matériel            (frontière C)  |
|     lire les entrées, écrire les sorties,        |
|     lire l'horloge, attendre                     |
+------------------------+-------------------------+
|  1a. Simulation        |  1b. Raspberry Pi       |
|      terminal, clavier |      broches, libgpiod  |
+------------------------+-------------------------+
```

| Couche | Rôle | Connaît le carrefour ? |
|---|---|---|
| 3. Programme | Ce qui est spécifié dans `modes.md` et `cycle.md` | Oui, entièrement |
| 2. Moteur | Fait tourner n'importe quel programme, comme un vrai API | Non |
| 1. Interface | Un petit jeu de fonctions, toujours les mêmes | Non |
| 1a et 1b | Deux réalisations de l'interface, choisies à la compilation | Non |

Règles :

- Une couche ne parle qu'à la couche juste en dessous.
- Le programme (couche 3) ne touche jamais le matériel.
- La couche 2 est réutilisable : un autre sujet que le carrefour ne demande de réécrire que la couche 3.

## 4. Le cycle de scrutation

Le moteur répète sans fin les mêmes quatre étapes, à période fixe.

| Ordre | Étape | Détail |
|---|---|---|
| 1 | Lire les entrées | Toutes les entrées sont lues d'un coup et rangées dans une image mémoire |
| 2 | Exécuter le programme | Le programme lit l'image des entrées et écrit dans l'image des sorties |
| 3 | Écrire les sorties | Contrôle de sécurité, puis toutes les sorties sont écrites d'un coup |
| 4 | Finir la période | Nourrir le chien de garde, puis attendre la fin de la période |

Conséquences :

- Pendant un tour, le programme voit des entrées figées : une entrée qui change en cours de tour n'est prise en compte qu'au tour suivant.
- Le contrôle "deux verts en conflit" est placé à l'étape 3, dans le moteur, juste avant l'écriture. Aucun programme ne peut le contourner.
- Si le programme se bloque, l'étape 4 n'est plus atteinte : le chien de garde n'est plus nourri.

La période de scrutation est un paramètre. Sa valeur reste à fixer.

## 5. L'horloge globale

Le moteur tient une horloge unique, lue une fois par tour à l'étape 1.

| Règle | Raison |
|---|---|
| C'est un temps qui ne recule jamais et ne saute pas | Les durées restent justes même si l'heure du système est corrigée |
| Elle est indépendante de l'heure du jour | L'automate n'a pas besoin de savoir quelle heure il est |
| Toutes les temporisations s'appuient sur elle | Une seule base de temps pour le cycle, les modes et la batterie |
| En simulation, elle peut être accélérée ou avancée à la main | Pour tester 4 heures de batterie sans attendre 4 heures |

## 6. La frontière avec le matériel

L'interface de la couche 1 se limite à quelques opérations :

| Opération | Rôle |
|---|---|
| Initialiser | Préparer les entrées et les sorties |
| Lire les entrées | Rendre l'état de toutes les entrées |
| Écrire les sorties | Appliquer l'état de toutes les sorties |
| Lire l'horloge | Rendre le temps écoulé |
| Attendre | Suspendre jusqu'à la fin de la période |
| Nourrir le chien de garde | Signaler que l'automate est vivant |
| Arrêter | Mettre les sorties dans un état sûr et libérer le matériel |

Les deux réalisations offrent exactement ces opérations :

| Réalisation | Entrées | Sorties | Usage |
|---|---|---|---|
| 1a. Simulation | Touches du clavier | Affichage des feux dans le terminal | Développement sur le poste de travail |
| 1b. Raspberry Pi | Broches du Pi | Broches du Pi | La maquette |

Le code des couches 2 et 3 est identique dans les deux cas. Ce qui est validé en simulation est donc le code qui tourne sur le Pi.

## 7. Ce qui reste à fixer

| N° | Point |
|---|---|
| 1 | La liste précise des entrées et des sorties |
| 2 | La période de scrutation |
| 3 | L'organisation des fichiers du dépôt |
| 4 | L'outil de compilation |
| 5 | La façon d'écrire un grafcet en Fortran dans la couche 3 |
| 6 | Le matériel de la maquette |

Non vérifié à ce jour : la version de `libgpiod` fournie par Raspberry Pi OS, et la façon dont `gfortran` lit une horloge monotone. Ces deux points sont à contrôler avant d'écrire le code.
