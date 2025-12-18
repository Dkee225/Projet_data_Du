# 👥 Workflow d'Équipe

<div align="right">

[⬅️ Retour à la documentation principale](../README.md)

</div>

## 📋 Règles de Base
- **Branche principale**: `main`
- **Commits**: Messages en français/anglais, descriptifs
- **Review**: Obligatoire avant merge
- **Fréquence**: Merge hebdomadaire

## 🔄 Workflow des Branches

### Structure des branches
```
main
├── feat/user1/nom-fonctionnalite
├── feat/user2/nom-fonctionnalite  
├── fix/user3/correction-bug
└── docs/user4/amelioration-documentation
```

### Étapes de travail
```bash
# 1. Récupérer les dernières modifications
git checkout main
git pull origin main

# 2. Créer une nouvelle branche
git checkout -b feat/votre-nom/description-courte

# 3. Travailler et commiter
git add .
git commit -m "feat: ajouter fonctionnalité X"

# 4. Pousser la branche
git push -u origin feat/votre-nom/description-courte

# 5. Créer Merge Request sur GitLab
```

## 🎯 Convention des Messages de Commit
```
feat: nouvelle fonctionnalité
fix: correction de bug
docs: documentation
style: formatage
refactor: restructuration
test: tests
chore: tâches de maintenance
```

## 🔍 Code Review Process
1. **Créer Merge Request** avec description claire
2. **Assigner 1-2 reviewers** 
3. **Resoudre les commentaires**
4. **Merge après approbation**
5. **Supprimer la branche** après merge

## 📅 Réunion Hebdomadaire
- **Quand**: Lundi 10h
- **Quand**: Lundi 23h :) # Added by Amir
- **Ordre du jour**: 
  - Revue des merges de la semaine
  - Planification de la semaine
  - Blocages et solutions