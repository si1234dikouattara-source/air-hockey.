# 🏒 Air Hockey Néon

Jeu d'air hockey en HTML5, style néon. Un seul fichier, aucune dépendance, fonctionne hors ligne, à la souris comme au tactile.

**▶️ Jouer :** `https://si1234dikouattara-source.github.io/air-hockey/` *(après activation de GitHub Pages, voir ci-dessous)*

## Modes de jeu

| Mode | Description |
|------|-------------|
| **Solo** | Contre le robot, 3 difficultés (facile, normal, difficile). Premier à 7 buts. |
| **Duo** | À deux sur le même écran, en tactile. |
| **Tournoi** | 3 matchs de suite (premier à 7 buts) contre Robot Bronze, Argent puis Or, de plus en plus forts. Une défaite vous élimine. |
| **Défi 60 s** | Marquez un maximum de buts en 60 secondes. Le record est sauvegardé. |

## Commandes

- **Souris / doigt** : faites glisser pour déplacer votre maillet.
- **Bouton ⏸** : pause.

## Power-ups

Un bonus apparaît au milieu de la table toutes les 8 à 14 secondes. Il est activé quand un palet le touche, au profit du dernier joueur qui a touché ce palet.

| Bonus | Effet |
|-------|-------|
| **×3** | 2 palets supplémentaires pendant 12 s |
| **XL** | Maillet agrandi pendant 8 s |
| **❄** | Palets ralentis pendant 6 s |

## Skins

Quatre skins de maillet et de palet (Néon, Or, Vert, Violet), choisis dans le menu et mémorisés sur l'appareil.

## Fichiers

```
index.html      Le jeu complet (HTML, CSS, JS)
confidentialite.html  Politique de confidentialité
conditions.html       Conditions d'utilisation
ads.txt         Fichier AdSense
icon.svg        Icône / favicon
manifest.json   Installation sur téléphone (PWA légère)
LICENSE         Licence MIT
.gitignore
```

## Lancer en local

Ouvrez simplement `index.html` dans un navigateur. Aucune installation nécessaire.

## Publier sur GitHub Pages

1. Déposez tous les fichiers à la **racine** du dépôt.
2. Allez dans **Settings → Pages**.
3. Source : **Deploy from a branch**, branche `main`, dossier `/ (root)`.
4. Enregistrez. Le jeu est en ligne sous 1 à 2 minutes.

> Conseil : nommez le dépôt `air-hockey` (sans point final).

## Monétisation

Le jeu fonctionne sans publicité. Plusieurs pistes, à combiner :

- **Publicité (AdSense)** : un emplacement `<div id="ad-slot" hidden>` est déjà prévu dans `index.html`. Remplacez son contenu par votre code AdSense et retirez `hidden`. L'approbation n'est pas automatique, et une adresse en `github.io` est souvent refusée : un **nom de domaine personnalisé** augmente vos chances.
- **Dons** : dans `index.html`, renseignez `DONATE_URL` (ligne `const DONATE_URL = ''`) avec votre lien Ko-fi, Buy Me a Coffee ou GitHub Sponsors. Le bouton « Soutenir le jeu » apparaît alors dans le menu.
- **itch.io** : publiez le jeu en HTML5 (zip contenant `index.html`) avec un prix libre.
- **Vente directe** : proposez une version enrichie (skins, modes) ou le code source.

## Personnalisation

Les constantes en haut du script (`index.html`) règlent le jeu : taille de la table, rayon du palet et des maillets, score de victoire (`WIN_SCORE`), durée du défi (`CHALLENGE_TIME`), vitesse du robot, couleurs néon.

## Idées d'évolution

- Mode survie (le robot accélère à chaque but)
- Obstacles sur la table

## Licence

[MIT](LICENSE) : vous pouvez utiliser, modifier et vendre ce code en conservant la mention de licence.
