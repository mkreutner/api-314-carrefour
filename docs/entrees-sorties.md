# Entrées et sorties

## 1. Objet

Ce document donne la liste des signaux que l'automate lit et commande.

Il sert aux deux réalisations de l'interface matériel décrites dans [`architecture.md`](architecture.md) : la simulation et le Raspberry Pi.

Il ne donne pas encore de numéros de broches : l'affectation se fera au moment du câblage.

## 2. Sorties

| N° | Sortie | Feu | Vient de |
|---|---|---|---|
| S1 | Lampe rouge | F1 | Le carrefour |
| S2 | Lampe jaune | F1 | Le carrefour |
| S3 | Lampe verte | F1 | Le carrefour |
| S4 | Lampe rouge | F2 | Le carrefour |
| S5 | Lampe jaune | F2 | Le carrefour |
| S6 | Lampe verte | F2 | Le carrefour |
| S7 | Lampe rouge | F3 | Le carrefour |
| S8 | Lampe jaune | F3 | Le carrefour |
| S9 | Lampe verte | F3 | Le carrefour |
| S10 | Lampe rouge | F4 | Le carrefour |
| S11 | Lampe jaune | F4 | Le carrefour |
| S12 | Lampe verte | F4 | Le carrefour |
| S13 | Voyant "défaut général" | Armoire | Distinguer à l'œil un défaut d'une maintenance : les feux clignotent de la même façon |
| S14 | Voyant "sur batterie" | Armoire | L'alarme "sur batterie" de `modes.md`, section 8 |

Total : 14 sorties.

## 3. Entrées

| N° | Entrée | Organe | Vient de |
|---|---|---|---|
| E1 | Sélecteur, contact "manuel" | Sélecteur à 3 positions | `modes.md`, section 9 |
| E2 | Sélecteur, contact "maintenance" | Sélecteur à 3 positions | `modes.md`, section 9 |
| E3 | Pas à pas | Bouton | `modes.md`, section 5 |
| E4 | Acquittement | Bouton | `modes.md`, sections 5, 6 et 7 |
| E5 | Arrêt d'urgence | Bouton | `modes.md`, section 7 |
| E6 | Relecture de la lampe rouge | F1 | `modes.md`, section 7 |
| E7 | Relecture de la lampe rouge | F2 | `modes.md`, section 7 |
| E8 | Relecture de la lampe rouge | F3 | `modes.md`, section 7 |
| E9 | Relecture de la lampe rouge | F4 | `modes.md`, section 7 |
| E10 | Présence du secteur | Alimentation | `modes.md`, section 8 |
| E11 | Tension batterie basse | Batterie | `modes.md`, section 8 |
| E12 | Forçage du dégradé sur batterie | Bouton | `modes.md`, section 8 |

Total : 12 entrées.

### Le sélecteur

Le sélecteur à 3 positions est lu sur 2 contacts.

| Position | E1 "manuel" | E2 "maintenance" |
|---|---|---|
| Manuel | Actif | Inactif |
| Auto | Inactif | Inactif |
| Maintenance | Inactif | Actif |
| Impossible | Actif | Actif |

La position "auto" est celle où aucun contact n'est actif.

Le cas où les deux contacts sont actifs ne peut pas arriver avec un sélecteur en bon état. Ce que fait l'automate dans ce cas reste à préciser.

## 4. Bilan

| Type | Nombre |
|---|---|
| Sorties | 14 |
| Entrées | 12 |
| Total | 26 |

## 5. Contraintes de câblage

Ces points concernent la maquette sur le Raspberry Pi 4. Ils ne touchent pas la simulation.

| Contrainte | Détail |
|---|---|
| Ventilateur | Il occupe les bornes 1, 4 et 6 du connecteur du Pi |
| Carte de report | Une carte avec sa nappe amène les 40 bornes sur une plaque d'essai. Elle n'ajoute pas de broches |
| Conflit | La nappe se branche sur tout le connecteur : le ventilateur ne peut pas y rester enfiché en même temps |
| Marge | Le besoin est de 26 signaux. Le nombre de broches libres du Pi 4 est à vérifier, il est du même ordre |

## 6. Points ouverts

| N° | Point |
|---|---|
| 1 | Affectation des signaux aux broches du Pi |
| 2 | Niveau actif de chaque signal : un contact fermé donne-t-il un niveau haut ou bas ? |
| 3 | Comportement si les deux contacts du sélecteur sont actifs en même temps |
| 4 | Rôle exact des bornes 1, 4 et 6 du connecteur, à contrôler sur le schéma officiel |
| 5 | Nombre exact de broches libres sur le Pi 4 |
| 6 | Façon de brancher le ventilateur avec la nappe en place |
| 7 | Besoin éventuel d'un composant qui ajoute des entrées et des sorties |
| 8 | Façon de relire une lampe rouge : quel montage ? |
| 9 | Origine des signaux E10 et E11 : dépend du choix de la batterie |
