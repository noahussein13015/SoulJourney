# Niveaux

## Niveau 1 — Tutoriel (`SpawnDungeon`)

### État actuel de la scène (2026-12-01)
La scène a été réorganisée par l'utilisateur et ne suit plus encore le plan ci-dessous. Contenu réel de `Rooms/` :

| # | Caméra | Contenu |
|---|---|---|
| 0 | `SpawnRoomCameraPosition` (306, 213) | l'âme (360, 288), `SoulPortal1` → salle 1 |
| 1 | `HallCameraPosition` (306, -88) | `Human1`, `Lever` → `MaterialDoor1` (verrouillée) → salle 2 |
| 2 | `Room3CameraPosition` (367, -733) | `Human2`, `SoulPortal2` ↔ `SoulPortal3` |

Le plan à 5 salles ci-dessous reste la cible de design.

### Plan cible
Une salle = une mécanique, la dernière les combine. Les murs et le sol sont à dessiner dans le tilemap ; les nœuds sont placés.
Une salle fait 640×360 (taille de l'écran). Les salles 2 à 4 sont alignées à droite du Hall, espacées de 640 px.

| # | Nom | Caméra | Enseigne |
|---|---|---|---|
| 0 | SpawnRoom | (306, 213) | bouger l'âme, prendre un SoulPortal |
| 1 | Hall | (306, -88) | posséder un Humain, passer une porte |
| 2 | ReleaseRoom | (946, -88) | sortir d'un corps, le laisser derrière soi |
| 3 | LeverRoom | (1586, -88) | le levier retire les barreaux |
| 4 | RelayRoom | (2226, -88) | combiner : utiliser deux corps à tour de rôle |

### Salle 0 — Le réveil
- **Contenu :** l'âme seule (`PlayerSoul`, (360, 288)), `SoulPortal1` → salle 1.
- **Solution :** aller sur le portail, appuyer sur E.

### Salle 1 — Le premier corps
- **Contenu :** `Human` (288, 9), `MaterialDoor1` (306, -240, non verrouillée) → salle 2. `SoulPortal2` (298, 43) ramène à la salle 0 (pas une sortie).
- **Solution :** posséder l'Humain, se placer devant la porte, appuyer sur E.
- **Le joueur comprend :** l'âme ne traverse pas les portes, un corps oui.

### Salle 2 — Se libérer
- **Contenu :** l'Humain arrive en (866, -28) ; la seule sortie est `SoulPortal3` (1026, -88) → salle 3.
- **Solution :** appuyer sur E sans rien devant pour sortir du corps, aller au portail.
- **Le joueur comprend :** un corps ne prend pas les portails ; chacun a son chemin.

### Salle 3 — Le levier
- **Contenu :** l'âme arrive en (1506, -28). `Human2` (1566, 2), `Lever` (1506, -128), `MaterialDoor2` (1666, -160, verrouillée) → salle 4. `Lever.Toggled` → `MaterialDoor2`.
- **Solution :** posséder l'Humain, tirer le levier, passer la porte.
- **Le levier et la porte doivent être visibles sur le même écran.**

### Salle 4 — Le relais
- **Contenu :** salle coupée en deux par un mur vertical au milieu (x ≈ 2226), à dessiner.
  - **Côté A** (gauche) : `Human2` arrive en (2046, -28) ; `MaterialDoor3` (2106, -160, verrouillée) = sortie ; `SoulPortal4` (2146, 62) → côté B.
  - **Côté B** (droite) : l'âme arrive en (2286, 32) ; `Human3` (2386, -48), `Lever2` (2306, -128), `SoulPortal5` (2406, 72) → retour côté A en (2086, 62).
  - `Lever2.Toggled` → `MaterialDoor3`.
- **Solution :** sortir de `Human2`, portail vers B, posséder `Human3`, tirer le levier, sortir, portail vers A, reposséder `Human2`, passer la porte.
- **Le joueur comprend :** laisser un corps en place et en utiliser un autre.

### Vérifications de design
- **Pas de blocage possible :** l'âme peut toujours revenir vers un corps ou un portail, et un levier se remet dans les deux sens. Pas besoin de remise à zéro de salle pour ce niveau.
- **Zones de possession :** aucun hôte n'est proche d'un autre (les deux de la salle 4 sont séparés par le mur), donc pas de chevauchement.
- **Portail et hôte :** un hôte proche a priorité sur un portail. Les portails sont placés loin des points où l'âme sort d'un corps.

### Reste à faire
- Faire correspondre la scène au plan cible ; dessiner les murs et le sol des salles 2 à 4 (et le mur de séparation de la salle 4).
- **Fin du niveau :** `MaterialDoor3` n'a pas de `TeleportationPoint`, elle s'ouvre mais ne mène nulle part.
- *(optionnel)* indications de touches (« E ») dans les salles 0 à 2.
