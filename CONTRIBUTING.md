# Guide de travail en équipe

Ce document explique comment on organise le travail à deux (ou plus) sur ce projet,
pour que chacun voie clairement les évolutions sans écraser le travail de l'autre.

## 🌿 Stratégie de branches

- `main` → toujours stable, ne contient que du code qui fonctionne.
- `develop` → branche d'intégration, on y fusionne les fonctionnalités terminées.
- `feature/nom-de-la-fonctionnalite` → une branche par tâche/fonctionnalité.

Exemples :
```
feature/creation-contribuable
feature/formulaire-paiement
feature/authentification
```

### Workflow au quotidien

1. Se mettre à jour avant de commencer :
   ```bash
   git checkout develop
   git pull
   ```
2. Créer sa branche de travail :
   ```bash
   git checkout -b feature/ma-tache
   ```
3. Travailler, committer régulièrement (petits commits clairs) :
   ```bash
   git add .
   git commit -m "feat: ajout du formulaire d'enregistrement contribuable"
   ```
4. Pousser sa branche :
   ```bash
   git push -u origin feature/ma-tache
   ```
5. Ouvrir une Pull Request vers `develop` sur GitHub, se relire mutuellement, puis fusionner.

## ✍️ Convention de messages de commit

On préfixe chaque commit pour s'y retrouver facilement dans l'historique :

| Préfixe    | Utilisation                                  |
|------------|-----------------------------------------------|
| `feat:`    | Nouvelle fonctionnalité                       |
| `fix:`     | Correction de bug                             |
| `docs:`    | Documentation                                 |
| `refactor:`| Réorganisation du code sans changement de comportement |
| `style:`   | Mise en forme (indentation, etc.)             |
| `test:`    | Ajout ou modification de tests                |

Exemple : `git commit -m "fix: correction du calcul du montant de la taxe"`

## 📝 Suivi d'avancement

Chaque évolution notable du projet (fonctionnalité terminée, décision technique, blocage rencontré)
est ajoutée dans `docs/suivi-avancement.md`, avec la date.
