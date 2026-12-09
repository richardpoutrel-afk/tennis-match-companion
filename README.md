# Tennis Match Companion

Application web mobile installable (PWA) de coaching tactique au changement de côté.

## Mise en ligne sur GitHub Pages

1. Créez un dépôt GitHub public, par exemple `tennis-match-companion`.
2. Décompressez l'archive et ajoutez **le contenu du dossier** à la racine du dépôt.
3. Validez avec **Commit changes** sur la branche `main`.
4. Dans **Settings > Pages > Build and deployment**, choisissez **GitHub Actions** comme source.
5. Ouvrez l'onglet **Actions** et attendez la fin du workflow `Deploy to GitHub Pages`.
6. L'adresse de l'application apparaîtra dans **Settings > Pages** et dans le résumé du workflow.

## Installation sur téléphone

### iPhone / iPad
Ouvrez l'adresse avec Safari, touchez **Partager**, puis **Sur l'écran d'accueil**.

### Android
Ouvrez l'adresse avec Chrome, puis utilisez **Installer l'application** ou le bouton d'installation affiché dans l'application.

## Fonctionnement

- Les données sont conservées localement dans le navigateur avec `localStorage`.
- L'application fonctionne hors connexion après une première ouverture réussie.
- Aucune donnée n'est envoyée vers un serveur.
- Le coach est personnalisé pour Richard : droitier, niveau ~30, coup droit lifté dominant, revers une main, bonne mobilité, bonne condition physique, retour plus performant que le service.

## Test local facultatif

Un service worker ne fonctionne pas correctement en ouvrant directement le fichier. Lancez plutôt un petit serveur local :

```bash
python3 -m http.server 8080
```

Puis ouvrez `http://localhost:8080`.
