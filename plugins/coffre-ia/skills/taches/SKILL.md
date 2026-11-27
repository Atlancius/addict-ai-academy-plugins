---
name: taches
description: Tient ta liste de tâches dans un fichier TASKS.md (En cours, En attente, Un jour, Fait), avec un tableau de bord local. À utiliser sur « mes tâches », « ajoute une tâche », « rappelle-moi de », « c'est fait », « j'attends quoi », ou pour tirer les tâches d'une note de réunion.
license: Apache-2.0
---

# Tâches (TASKS.md)

`${CLAUDE_SKILL_DIR}` = le dossier de ce skill (dans Codex : le dossier qui contient ce SKILL.md). Les tâches vivent dans `TASKS.md`, dans le dossier de travail courant ; l'utilisateur et l'agent le modifient tous les deux.

## Premier usage

1. `TASKS.md` absent : le créer avec exactement ce contenu, sans tâche d'exemple :

```markdown
# Tâches

## En cours

## En attente

## Un jour

## Fait
```

2. Tableau de bord : si `dashboard.html` manque dans le dossier de travail, y copier `${CLAUDE_SKILL_DIR}/assets/dashboard.html` sans le modifier, puis dire : « Le tableau de bord est dans `dashboard.html` : ouvre-le dans Chrome ou Edge, clique sur "Select TASKS.md" et choisis le fichier. » Ne jamais lancer le navigateur par une commande. Le tableau de bord lit et écrit `TASKS.md` par l'API File System Access (Chrome et Edge seulement), enregistre seul et voit les modifications faites ailleurs. Ignorer son onglet Memory.

## Format

- En cours : `- [ ] **Titre** - contexte, pour <personne>, avant le <date>`
- En attente : ajouter `depuis le <date>`
- Fait : `- [x] ~~Titre~~ (<date>)`, déplacé dans Fait
- Détails en sous-puces. Garder Fait une semaine environ, puis vider.

## Demandes

| L'utilisateur dit | Action |
|---|---|
| « mes tâches », « qu'est-ce que j'ai à faire » | Lire le fichier ; résumer En cours et En attente ; signaler le retard ou l'urgent |
| « ajoute une tâche », « rappelle-moi de » | Ajouter à En cours au format ci-dessus, avec le contexte donné |
| « c'est fait pour X » | Trouver X, cocher, barrer, dater, déplacer dans Fait |
| « j'attends quoi » | Lister En attente avec la durée d'attente de chacune |
| notes de réunion ou de conversation | Proposer engagements, actions confiées, relances ; n'ajouter qu'après confirmation |

Plusieurs tâches correspondent à « c'est fait pour X » : lister les candidates et demander. Après chaque modification, relire la section pour vérifier que le fichier suit toujours le modèle.
