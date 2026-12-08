# Journal des fonctionnalités

Le plus récent en haut. Format : date — titre, puis ce qui a été fait, les fichiers et ce qu'il reste à faire.

---

## 2026-12-08 — Correction du tremblement des déplacements (interpolation physique)
- Problème : léger tremblement en déplaçant l'âme, et le Human en diagonale. Cause : la physique tourne à 60 Hz, moins vite que l'écran, donc le corps n'avance pas à chaque image. En diagonale, le snap au pixel fait sauter X et Y sur des images différentes.
- Activé `physics/common/physics_interpolation` dans `project.godot` : l'affichage est interpolé entre deux ticks physiques.
- Les téléportations appellent `ResetPhysicsInterpolation()` pour que le corps ne glisse pas à l'écran depuis son ancienne position (`SpawnDungeon.PlayTransition` ; `PlayerSoul.OnStateChanged` à la sortie d'un corps).
- La `Camera2D` de `SpawnDungeon` a l'interpolation désactivée (`PhysicsInterpolationMode = Off`), car elle est déplacée par un tween et non dans la physique.
- **Fichiers :** `project.godot`, `Components/Areas/SpawnDungeon/Scripts/SpawnDungeon.cs`, `Components/PlayerSoul/Scripts/PlayerSoul.cs`.
- **Reste à faire :** tester en jeu. Si un léger effet d'escalier reste en diagonale, on peut envisager de désactiver `2d/snap/snap_2d_transforms_to_pixel` (décision de rendu à prendre avec l'utilisateur).

## 2026-12-01 — Réparation de SpawnDungeon après réorganisation des nœuds
- L'utilisateur a rangé la scène par salle (`Rooms/<index>/` avec hôtes, `Levers/`, `Doors/`, `Doors/TeleportationPoints/`). Architecture conservée, seules les références cassées ont été réparées.
- Reconnecté les signaux perdus : `TeleportRequested` de `SoulPortal1`, `MaterialDoor1`, `SoulPortal2`, `SoulPortal3` → `SpawnDungeon.OnTeleportRequested` ; `Lever.Toggled` → `MaterialDoor1.OnLeverToggled`.
- `TeleportationPoint` vides remplis avec le TP du même nom : `MaterialDoor1` → `MaterialDoor1TP`, `SoulPortal2` → `SoulPortal2TP`, `SoulPortal3` → `SoulPortal3TP`.
- `RoomCameraPositions` : retiré les deux entrées `null` en fin de tableau (aller vers une salle 3 ou 4 aurait planté).
- Vérifié : `dotnet build` OK, le jeu se lance sans erreur en headless.
- **Fichiers :** `Components/Areas/SpawnDungeon/spawn_dungeon.tscn`, `IA Documentation/Composants.md`, `IA Documentation/Architecture.md`.
- [Niveaux.md](Niveaux.md) : ajout d'une section « État actuel de la scène » (3 salles) ; le plan à 5 salles reste la cible.
- **Reste à faire :** faire correspondre la scène au plan cible.

## 2026-11-26 — Plan du niveau 1 (tutoriel) et placement des nœuds
- **Décision de design :** le premier niveau est un tutoriel de 5 salles, une mécanique par salle, la dernière les combine. L'histoire n'est pas un prérequis : seul un court point de départ est à écrire. Plan complet dans [Niveaux.md](Niveaux.md).
- `SpawnDungeon` : 3 nouvelles caméras (`ReleaseRoom` 2, `LeverRoom` 3, `RelayRoom` 4) ajoutées à `RoomCameraPositions`.
- `MaterialDoor1` (Hall) n'est plus verrouillée et mène à la salle 2. Le `Lever` est déplacé en salle 3 et contrôle `MaterialDoor2`.
- Nouveaux nœuds : `SoulPortal3`, `SoulPortal4`, `SoulPortal5`, `MaterialDoor2`, `MaterialDoor3` (+ points de téléportation), `Lever2`, `Human2`, `Human3`. Tous les `TeleportRequested` sont connectés à `SpawnDungeon`.
- Vérifié : la scène se charge sans erreur (Godot en headless).
- **Fichiers :** `Components/Areas/SpawnDungeon/spawn_dungeon.tscn`, `IA Documentation/Niveaux.md`.
- **Reste à faire dans l'éditeur :** dessiner les murs et le sol des salles 2 à 4 (et le mur de séparation de la salle 4), ajuster les positions si besoin, tester le parcours complet ; créer la fin du niveau (`MaterialDoor3` n'a pas de destination).

## 2026-11-26 — Porte verrouillée par barreaux, contrôlée par le levier
- **Décision de design :** pas de herse. Le levier contrôle un état verrouillé de `MaterialDoor` : des barreaux sont dessinés devant la porte et elle ne peut plus être utilisée. Levier sur on = barreaux retirés, la porte reprend son comportement normal (ouverte/fermée selon l'hôte dans la `DetectionZone`).
- `MaterialDoor` : nouvel état `LOCKED` dans l'enum, export `StartsLocked`, réponse `OnLeverToggled(bool isOn)` connectée dans la scène (pas de `+=`). Tant que l'état est `LOCKED`, `UpdateState` ne fait rien ; levier on → `CLOSE` puis `UpdateState()`. `CanBeUsedBy` renvoie false si verrouillée : appuyer sur action devant une porte verrouillée fait sortir l'âme du corps, comme devant rien.
- Décision avec l'utilisateur : rester minimal, garder son style de code, connecter les signaux dans les scènes plutôt qu'en code.
- Nouveau nœud `Bars` (`Sprite2D`, caché par défaut) dans `material_door.tscn`, avec un sprite provisoire généré `Assets/DoorBarsSprite.png` (32×32, calé sur la forme de la porte).
- `SpawnDungeon` : levier déplacé en (254, -162) par l'utilisateur, `MaterialDoor1` a `StartsLocked = true`, et `Lever.Toggled` est connecté à `MaterialDoor1.OnLeverToggled`.
- **Fichiers :** `Components/Doors/Scripts/MaterialDoor.cs`, `Components/Doors/material_door.tscn`, `Assets/DoorBarsSprite.png`, `Components/Areas/SpawnDungeon/spawn_dungeon.tscn`.
- **Reste à faire dans l'éditeur :** ouvrir le projet pour que Godot importe `DoorBarsSprite.png` (et ajoute l'uid dans la scène) ; remplacer le sprite provisoire si besoin ; tester en jeu.

## 2026-11-25 — Levier : sprite, collision et placement
- Animations remplies avec `LeverSpritesheet.png` : `off` = région (0, 0), `on` = région (0, 16), 16×16 ; collision du corps réduite à 12×4, décalée de 6 px vers le bas.
- `CanBeUsedBy` simplifié en `return host is Human;`.
- Un levier est placé dans `SpawnDungeon` en (213, 206).
- **Fichiers :** `Components/Interactables/lever.tscn`, `Components/Interactables/Scripts/Lever.cs`, `Components/Areas/SpawnDungeon/spawn_dungeon.tscn`.
- **Reste à faire :** créer l'objet contrôlé (porte verrouillée / herse) et y connecter `Toggled`.

## 2026-11-23 — Création de la documentation IA
- Création du dossier `IA Documentation/` (README, Architecture, Composants, Journal) et d'un `CLAUDE.md` à la racine qui impose de la tenir à jour.

## 2026-11-23 — Levier (`Lever`) — commit `28d9a93`
- Nouvel interactable `Lever : StaticBody2D, IInteractable`, utilisable seulement par un `Human`.
- `Interact` bascule on/off, joue l'animation `on`/`off` et émet `Toggled(bool isOn)`.
- Aucune modification de `Host`, `Human` ou `PlayerSoul` : valide l'architecture `IInteractable`.
- L'export `StartsOn` a été retiré à la main après coup : le levier commence toujours sur off.
- **Fichiers :** `Components/Interactables/Scripts/Lever.cs`, `Components/Interactables/lever.tscn`, `Assets/LeverSpritesheet.png`.
- **Reste à faire :** remplir les animations avec `LeverSpritesheet.png`, ajuster les collisions, placer un levier dans une salle et créer l'objet qu'il contrôle (porte verrouillée / herse).

## 2026-11-23 — Décision de design : pas de grille
- La grille (obstacle que seule l'âme traverse) est abandonnée ; le **SoulPortal** remplit ce rôle. Le layer 7 `Grid` reste nommé mais inutilisé. Le README principal mentionne encore la grille.

## Avant la documentation (historique git)
- `9e03168` architecture d'héritage des hôtes : `Host` abstraite, scènes héritées, `IInteractable`.
- `685c0bd` README remplacé par la banque d'idées (hôtes, objets, progression).
- `0852627` ajout de `SoulPortal2` pour revenir à la salle de départ.
- `911a471` corrections de bugs, transitions de caméra améliorées.
- `d3bc538` style de code mis à jour.
