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

Ce qui n'est pas encore décidé est marqué **à préciser** et repris dans la section 11.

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
| **Défaut général** | Une des 4 causes de défaut | Jaune clignotant général | Acquittement, puis le mode du sélecteur |

La marche sur batterie n'est pas un mode comme les autres : c'est un état de l'alimentation, décrit en section 8.

Un seul sélecteur à 3 positions choisit le mode. Manuel et maintenance ne peuvent donc jamais être actifs en même temps. Le sélecteur, les priorités et le démarrage sont décrits en section 9.

Transitions décidées à ce jour :

```mermaid
stateDiagram-v2
    state "Démarrage" as Demarrage
    state "Auto" as Auto
    state "Manuel, attente" as ManuelAttente
    state "Manuel, pas à pas" as ManuelPas
    state "Maintenance" as Maintenance
    state "Défaut général" as DefautGeneral
    state "Tout rouge" as ToutRouge

    [*] --> Demarrage
    Demarrage --> ToutRouge: sélecteur sur auto
    Demarrage --> ManuelAttente: sélecteur sur manuel
    Demarrage --> Maintenance: sélecteur sur maintenance
    ToutRouge --> Auto: fin de la temporisation

    Auto --> ManuelAttente: sélecteur sur manuel
    ManuelAttente --> ManuelPas: premier appui
    ManuelPas --> ManuelPas: appui, phase suivante
    ManuelAttente --> ToutRouge: sélecteur sur auto, puis acquittement
    ManuelPas --> ToutRouge: sélecteur sur auto, puis acquittement

    Auto --> Maintenance: sélecteur sur maintenance
    ManuelAttente --> Maintenance: sélecteur sur maintenance
    ManuelPas --> Maintenance: sélecteur sur maintenance
    Maintenance --> ManuelAttente: sélecteur sur manuel
    Maintenance --> ToutRouge: sélecteur sur auto, puis acquittement, sans défaut mémorisé
    Maintenance --> DefautGeneral: sélecteur sur auto, puis acquittement, avec défaut mémorisé

    Demarrage --> DefautGeneral: cause de défaut présente
    Auto --> DefautGeneral: cause de défaut détectée
    ManuelAttente --> DefautGeneral: cause de défaut détectée
    ManuelPas --> DefautGeneral: cause de défaut détectée
    DefautGeneral --> ToutRouge: acquittement, cause absente, sélecteur sur auto
    DefautGeneral --> ManuelAttente: acquittement, cause absente, sélecteur sur manuel
    DefautGeneral --> Maintenance: acquittement, cause absente, sélecteur sur maintenance
```

Ce diagramme ne montre pas la marche sur batterie : ses transitions restent à préciser.

## 4. Mode auto

Le carrefour enchaîne ses phases tout seul.

Le détail du cycle (quel feu pour quelle voie, phases, durées) est dans [`cycle.md`](cycle.md).

Toutes les durées citées dans ce document sont des paramètres. Leurs valeurs par défaut sont réunies dans `cycle.md`, section 5.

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
| Si une cause de défaut apparaît, le carrefour passe aussitôt en défaut général et le bouton de pas à pas ne fait plus rien | (choix) |

## 6. Mode maintenance

Un technicien intervient sur l'armoire ou sur un feu.

| Étape | Action | Feux | Étiquette |
|---|---|---|---|
| Entrée | Sélecteur sur "maintenance" | Jaune clignotant général | (choix) |
| Sortie | Sélecteur sur "auto", puis appui sur le bouton d'acquittement | Tout rouge | (choix) |
| Reprise | Automatique à la fin du tout rouge | Cycle auto | (choix) |

Remettre le sélecteur sur "auto" ne suffit pas : sans acquittement, le carrefour reste au jaune clignotant.

### Défaut pendant la maintenance

Une cause de défaut qui apparaît pendant la maintenance est mémorisée comme dans les autres modes, même si le technicien l'a provoquée exprès, par exemple en débranchant une lampe rouge. (choix)

Les feux sont déjà au jaune clignotant : rien ne change à l'œil. La différence se voit à la sortie :

| Ordre | Action | État |
|---|---|---|
| 1 | Sélecteur sur "auto" | Maintenance, jaune clignotant |
| 2 | Premier appui sur l'acquittement | Sortie de maintenance. Un défaut est mémorisé : défaut général, toujours jaune clignotant |
| 3 | Second appui sur l'acquittement | Refusé si la cause est encore présente. Sinon tout rouge, puis cycle auto |

Deux appuis distincts : un appui acquitte une seule chose. (choix)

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
| Le défaut général l'emporte sur tous les autres modes. Règle révisable | (choix) |
| Le défaut reste mémorisé même si la cause disparaît | (choix) |
| La sortie demande un acquittement par un opérateur | (choix) |
| L'acquittement est refusé tant que la cause est présente | (choix) |
| Après un acquittement accepté, l'automate applique la position du sélecteur | (choix) |
| Pendant un défaut général, tourner le sélecteur ne change rien aux feux : sa position ne compte qu'au moment de l'acquittement | (choix) |

Suite d'un acquittement accepté, selon le sélecteur :

| Sélecteur | Suite | Étiquette |
|---|---|---|
| "auto" | Tout rouge, puis cycle auto | (choix) |
| "manuel" | Attente du mode manuel. Le jaune clignotant continue. Le premier appui sur le pas à pas lance la première phase | (choix) |
| "maintenance" | Mode maintenance. Le jaune clignotant continue | (choix) |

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

## 9. Sélecteur, priorités et démarrage

### Le sélecteur de mode

| Règle | Étiquette |
|---|---|
| Un seul sélecteur à 3 positions, dans cet ordre : "manuel", "auto", "maintenance" | (choix) |
| "auto" est au milieu : depuis "auto", chaque autre mode est à un cran, sans en traverser un troisième | (choix) |
| Une position n'est prise en compte que si elle reste stable pendant un temps donné : 1 s par défaut | (choix) |
| Un passage bref par une position intermédiaire est donc ignoré | (choix) |

Évolution prévue : verrouiller ce sélecteur par une clé, pour réserver la commande aux agents habilités comme le demande l'IISR (art. 110 C.4).

### L'acquittement

L'acquittement ne sert qu'à revenir au cycle auto. Aller vers un état prudent, ou y rester, ne demande rien à confirmer. (choix)

### Passages directs entre manuel et maintenance

| Sens | Feux | Acquittement | Étiquette |
|---|---|---|---|
| De manuel vers maintenance | Si une phase est en cours : fin au plus court, jaune fixe, rouge de dégagement. Puis jaune clignotant général | Non | (choix) |
| De maintenance vers manuel | Le jaune clignotant continue. Il devient l'attente du mode manuel : le premier appui lance le pas à pas | Non | (choix) |

### Priorités

| Règle | Étiquette |
|---|---|
| Le défaut général l'emporte sur tous les modes. Règle révisable | (choix) |
| Une cause de défaut est mémorisée quel que soit le mode en cours | (choix) |

### Démarrage

Cas visés : premier allumage, retour du courant après une batterie vide, redémarrage de l'automate.

| Ordre | Feux | Étiquette |
|---|---|---|
| 1 | Jaune clignotant général pendant 10 s par défaut | (choix) |
| 2 | Si le sélecteur est sur "auto" : tout rouge, puis cycle auto | (choix) |
| 2 bis | Si le sélecteur est sur "manuel" ou "maintenance" : le jaune clignotant continue, sans tout rouge | (choix) |

| Règle | Étiquette |
|---|---|
| Le carrefour repart seul, sans acquittement | (choix) |
| Les défauts mémorisés ne survivent pas à une coupure | (choix) |
| Au démarrage, l'automate contrôle les causes de défaut. Si l'une est présente : défaut général | (choix) |

## 10. Règles communes

| Règle | Étiquette |
|---|---|
| Jaune clignotant : seul le feu du milieu clignote, les deux autres sont éteints | (IISR, art. 110 C.6) |
| Rythme du clignotement : environ 1 s allumé, 1 s éteint | (IISR, art. 109-3) |
| En fonctionnement normal, les couleurs se suivent sans chevauchement et sans période d'extinction | (IISR, art. 109-4) |
| Toute reprise du cycle auto passe d'abord par un tout rouge : 5 s par défaut | (choix) |
| Toutes les durées sont des paramètres réglables. Leurs valeurs par défaut sont dans `cycle.md`, section 5 | (choix) |
| Une horloge globale sert de base de temps à tout l'automate : elle cadence les passages d'un état à l'autre et compte le temps sur batterie | (choix) |
| Cette horloge est un temps qui ne recule jamais et ne saute pas, indépendant de l'heure du jour | (choix) |

## 11. Points ouverts

Comportements à décider :

| N° | Point | Section |
|---|---|---|
| 1 | Fin de la marche sur batterie : retour du courant, batterie vide | 8 |
| 2 | Circuit indépendant pour le chien de garde | 7 |

Valeurs à fixer :

| N° | Valeur | Section |
|---|---|---|
| 3 | Seuils de durée et de tension pour le passage en dégradé sur batterie | 8 |

Évolution prévue, hors points ouverts :

| Évolution | Section |
|---|---|
| Verrouillage du sélecteur de mode par une clé | 9 |

## 12. Référence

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
