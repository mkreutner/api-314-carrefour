# Modes de fonctionnement du carrefour

## 1. Objet

Ce document décrit le comportement attendu du carrefour à feux tricolores piloté par API-314, mode par mode.

Il couvre : les modes, ce qui y fait entrer, ce que montrent les feux, ce qui en fait sortir.

Il ne couvre pas : le cycle du mode auto (durées, phases), le câblage, le code.

Chaque règle porte une étiquette :

| Étiquette | Sens |
|---|---|
| **(IISR)** | La règle vient de l'instruction interministérielle sur la signalisation routière, 6e partie |
| **(choix)** | La règle est un choix du projet |

Ce qui n'est pas encore décidé est marqué **à préciser** et repris dans la section 10.

## 2. Vocabulaire

Les couleurs des feux :

| Couleur | Sens |
|---|---|
| **Rouge** | On s'arrête |
| **Vert** | On circule |
| **Jaune fixe** | En fonctionnement normal : le feu va passer au rouge |
| **Jaune clignotant** | Le carrefour n'est pas en fonctionnement normal |

Les termes du document :

| Terme | Sens |
|---|---|
| Jaune | La couleur du feu du milieu. C'est le mot de l'IISR. Dans le langage courant on dit souvent "orange" : c'est la même |
| Jaune clignotant général | Les 4 feux clignotent au jaune en même temps |
| Tout rouge | Les 4 feux sont au rouge fixe en même temps |
| Maintenance | Mode où un technicien intervient. Appelé "en manutention" au début du projet |
| Acquittement | Appui d'un opérateur sur un bouton pour confirmer qu'il a pris en compte une situation |
| Rouge de dégagement | Temps où tous les feux sont au rouge, pour laisser le carrefour se vider entre deux phases |
| Phase | Une étape du cycle pendant laquelle un groupe de voies a le vert |

## 3. Vue d'ensemble

| Mode | Entrée | Feux | Sortie |
|---|---|---|---|
| **Auto** | Par défaut | Cycle normal | - |
| **Manuel** | Sélecteur sur l'armoire | Jaune clignotant d'attente, puis pas à pas | Sélecteur + acquittement, tout rouge, cycle auto |
| **Maintenance** | Sélecteur sur l'armoire | Jaune clignotant général | Sélecteur + acquittement, tout rouge, cycle auto |
| **Défaut général** | Une des 4 causes de défaut | Jaune clignotant général | Acquittement, tout rouge, cycle auto |

La marche sur batterie n'est pas un mode comme les autres : c'est un état de l'alimentation, décrit en section 8.

Un seul sélecteur à 3 positions choisit le mode : "auto", "manuel", "maintenance". Manuel et maintenance ne peuvent donc jamais être actifs en même temps. (choix)

Évolution prévue : verrouiller ce sélecteur par une clé, pour réserver la commande aux agents habilités comme le demande l'IISR (art. 110 C.4).

Transitions décidées à ce jour :

```mermaid
stateDiagram-v2
    state "Auto" as Auto
    state "Manuel, attente" as ManuelAttente
    state "Manuel, pas à pas" as ManuelPas
    state "Maintenance" as Maintenance
    state "Défaut général" as DefautGeneral
    state "Tout rouge" as ToutRouge

    Auto --> ManuelAttente: sélecteur sur manuel
    ManuelAttente --> ManuelPas: premier appui
    ManuelPas --> ManuelPas: appui, phase suivante
    ManuelAttente --> ToutRouge: sélecteur sur auto, puis acquittement
    ManuelPas --> ToutRouge: sélecteur sur auto, puis acquittement
    Auto --> Maintenance: sélecteur sur maintenance
    Maintenance --> ToutRouge: sélecteur sur auto, puis acquittement
    Auto --> DefautGeneral: cause de défaut détectée
    DefautGeneral --> ToutRouge: acquittement, cause absente
    ToutRouge --> Auto: fin de la temporisation
```

Ce diagramme ne montre pas la marche sur batterie, ni le démarrage, ni les passages directs entre manuel, maintenance et défaut général : ces transitions restent à préciser.

## 4. Mode auto

Le carrefour enchaîne ses phases tout seul.

Le détail du cycle (quel feu pour quelle voie, durées, capteurs) fera l'objet d'un document séparé, `docs/cycle.md`.

## 5. Mode manuel

Un agent fait avancer le carrefour pas à pas.

### Déroulé

| Étape | Action | Feux | Étiquette |
|---|---|---|---|
| Entrée | Sélecteur sur "manuel" | Le vert en cours est coupé dès que sa durée minimale est atteinte, puis jaune fixe, puis rouge de dégagement | (choix) |
| Attente | Aucune | Jaune clignotant général | (choix) |
| Prise en main | Premier appui de l'agent sur le bouton | Tout rouge, puis première phase | (choix) |
| Pas à pas | Un appui sur le bouton | Phase suivante | (choix) |
| Demande de sortie | Sélecteur sur "auto" | Rien ne change tant que l'acquittement n'est pas donné | (choix) |
| Sortie | Appui sur le bouton d'acquittement | Si une phase est en cours, elle se termine au plus court. Puis tout rouge, puis cycle auto depuis la première phase | (choix) |

Pendant l'attente au jaune clignotant, les feux ne règlent plus le carrefour : le code de la route s'applique, avec la priorité à droite ou la signalisation horizontale et verticale en place.

### Sécurités

| Règle | Étiquette |
|---|---|
| L'automate garde la main sur les jaunes fixes et les rouges de dégagement : l'agent ne peut pas les raccourcir ni les sauter | (choix) |
| La commande manuelle ne peut pas descendre sous la durée minimale du vert | (IISR, art. 110 C.4) |
| On ne passe jamais du vert au jaune clignotant d'un coup : jaune fixe et rouge de dégagement d'abord | (choix) |
| Remettre le sélecteur sur "auto" ne suffit pas : sans acquittement, le carrefour reste dans l'état où il est | (choix) |

## 6. Mode maintenance

Un technicien intervient sur l'armoire ou sur un feu.

| Étape | Action | Feux | Étiquette |
|---|---|---|---|
| Entrée | Sélecteur sur "maintenance" | Jaune clignotant général | (choix) |
| Sortie | Sélecteur sur "auto", puis appui sur le bouton d'acquittement | Tout rouge | (choix) |
| Reprise | Automatique à la fin du tout rouge | Cycle auto | (choix) |

Remettre le sélecteur sur "auto" ne suffit pas : sans acquittement, le carrefour reste au jaune clignotant.

## 7. Mode défaut général

L'automate a détecté une situation dangereuse ou un ordre d'arrêt.

### Causes

| Cause | Détection | Étiquette |
|---|---|---|
| Deux verts en conflit | Contrôle logiciel des sorties | (IISR, art. 110 C.5) |
| Rouge absent | Relecture de chaque lampe rouge, une par feu | (IISR, art. 110 C.5) |
| Chien de garde | Le programme ne répond plus | (choix) |
| Arrêt d'urgence | Bouton sur l'armoire | (choix) |

Seules les lampes rouges sont surveillées. Un vert ou un jaune grillé ne déclenche pas de défaut. (choix)

### Comportement

| Règle | Étiquette |
|---|---|
| Dès qu'une cause est détectée, le carrefour passe au jaune clignotant général | (IISR, art. 110 C.5) |
| Le défaut reste mémorisé même si la cause disparaît | (choix) |
| La sortie demande un acquittement par un opérateur | (choix) |
| L'acquittement est refusé tant que la cause est présente | (choix) |
| Après un acquittement accepté : tout rouge, puis cycle auto | (choix) |

Cas particulier du chien de garde : si le programme est bloqué, ce n'est plus lui qui peut faire clignoter les feux. Un circuit indépendant devra prendre le relais. Ce point relève du matériel et reste à préciser.

## 8. Marche sur batterie

En cas de panne de courant, une batterie prend le relais. L'automate continue de tourner.

| Règle | Étiquette |
|---|---|
| Autonomie visée : 4 heures | (choix) |
| Au début de la coupure : cycle normal, avec une alarme "sur batterie" | (choix) |
| Ensuite : passage au jaune clignotant général, pour ménager la batterie | (choix) |

Le passage au jaune clignotant se fait sur le premier de ces trois événements :

| Déclencheur | Seuil |
|---|---|
| Durée écoulée sur batterie | À préciser |
| Tension de la batterie trop basse | À préciser |
| Action d'un opérateur | Possible à tout moment |

Fin de la marche sur batterie (retour du courant, batterie vide) : **à préciser**.

## 9. Règles communes

| Règle | Étiquette |
|---|---|
| Jaune clignotant : seul le feu du milieu clignote, les deux autres sont éteints | (IISR, art. 110 C.6) |
| Rythme du clignotement : environ 1 s allumé, 1 s éteint | (IISR, art. 109-3) |
| En fonctionnement normal, les couleurs se suivent sans chevauchement et sans période d'extinction | (IISR, art. 109-4) |
| Toute reprise du cycle auto passe d'abord par un tout rouge de quelques secondes | (choix) |
| Une horloge globale sert de base de temps à tout l'automate : elle cadence les passages d'un état à l'autre et compte le temps sur batterie | (choix) |
| Cette horloge est un temps qui ne recule jamais et ne saute pas, indépendant de l'heure du jour | (choix) |

## 10. Points ouverts

| N° | Point | Section |
|---|---|---|
| 1 | Fin de la marche sur batterie : retour du courant, batterie vide | 8 |
| 2 | Seuils de durée et de tension pour le passage en dégradé sur batterie | 8 |
| 3 | Durée du tout rouge avant reprise | 9 |
| 4 | Priorités entre modes : que se passe-t-il si un défaut survient en manuel ou en maintenance ? | 3 |
| 5 | Passages directs par le sélecteur : de manuel à maintenance, et inversement | 3 |
| 6 | Séquence au démarrage de l'automate | 3 |
| 7 | Circuit indépendant pour le chien de garde | 7 |

Évolution prévue, hors points ouverts :

| Évolution | Section |
|---|---|
| Verrouillage du sélecteur de mode par une clé | 3 |

## 11. Référence

Source : IISR, 6e partie "Feux de circulation permanents", version consolidée de septembre 2025, publiée par le Cerema.

Le texte a été lu par l'intermédiaire d'un résumé, pas mot à mot. Les numéros d'articles sont à contrôler sur le texte avant de s'appuyer dessus.

| Sujet | Règle | Article |
|---|---|---|
| Jaune fixe | 3 s en agglomération, 5 s hors agglomération | 110 C.1 |
| Vert minimum | 6 s | 110 C.1 |
| Rouge de dégagement | Calculé avec 10 m/s pour les véhicules, 1 m/s pour les piétons | 110 C.2 |
| Attente maximale | 120 s | 110 C.3 |
| Commande manuelle | Réservée aux agents habilités, sans toucher au vert minimum ni au jaune fixe | 110 C.4 |
| Défaut détecté | Conflit de verts ou rouge absent : jaune clignotant général | 110 C.5 |
| Aspect du clignotant | Feu du milieu seul | 110 C.6 |

Ce que le texte ne décrit pas, et qui relève donc des choix du projet :

- la séquence de reprise après un jaune clignotant ;
- la sortie d'un défaut par acquittement ;
- la marche sur batterie.

Les normes des contrôleurs de carrefours (NF P 99-105, NF EN 12675) sont payantes et n'ont pas été lues.

Aucun carrefour réel ne sert de modèle : le carrefour d'API-314 est inventé.
