# Packs Addict AI Academy

Les packs de skills des formations d'[Addict AI Academy](https://academy.addictai.tech), à installer en deux commandes dans **Claude Code** ou **Codex**. Chaque pack regroupe les skills du métier enseigné : tu les appelles par leur nom, ou Claude les déclenche seul quand ta demande correspond à leur description.

| Pack | Formation | Ce qu'il fait |
|---|---|---|
| `second-brain` | Tronc commun, Obsidian | Installe automatiquement ton second cerveau : un coffre Obsidian rangé comme dans la formation (`INDEX.md`, `CLAUDE.md`, boîte `raw`, Git local), branché sur Claude Code et Codex |
| `coffre-ia` | Tronc commun | Lire, ranger et relier les notes de ton coffre Obsidian ; tenir tes tâches dans `TASKS.md` ; présenter une décision en 1-3-1 |
| `projet-solide` | Démarrer avec Claude Code | Préparer un projet (`CLAUDE.md` et réglages) ; vérifier sur le vrai parcours avant de dire « fini » ; écrire le test d'abord ; essai jetable ; doc à jour ; agents `explorer-depot` et `relire-diff` |
| `ecrire-et-veiller` | Bien utiliser Claude | Rédiger dans la voix de ta marque ; textes d'interface ; brainstorming ; veille des nouveautés ; `DESIGN.md` ; choix d'un design system |
| `assistants-ia` | ChatGPT et les autres assistants IA | Résumer une vidéo YouTube ; préparer une étude auprès des utilisateurs ; faire la synthèse de retours |
| `design-web` | Développer ton activité avec Claude Code | Architecture de site, design system, principes Apple, rendu natif sur mobile, choix de librairies, revue d'interface, spec de handoff |

## Installer

Une ligne à la fois, dans le Terminal (Mac) ou PowerShell (Windows). Il faut Git.

**Claude Code**

```bash
claude plugin marketplace add https://github.com/Atlancius/addict-ai-academy-plugins.git
```

```bash
claude plugin install coffre-ia@addict-ai-academy
```

Remplace `coffre-ia` par le pack de ta formation. Redémarre Claude Code ; `claude plugin list` affiche ce qui est installé.

**Codex** (application ChatGPT, mode Codex, ou CLI)

```bash
codex plugin marketplace add https://github.com/Atlancius/addict-ai-academy-plugins.git
```

```bash
codex plugin add coffre-ia@addict-ai-academy
```

## Mettre à jour

| Outil | Commande |
|---|---|
| Claude Code | `claude plugin marketplace update addict-ai-academy`, puis `claude plugin update coffre-ia@addict-ai-academy` |
| Codex | `codex plugin marketplace upgrade addict-ai-academy` |

## Se servir d'un skill

- Par son nom : `/coffre-ia:taches` dans Claude Code ; dans Codex, mentionne le skill `coffre-ia:taches`.
- Ou en le demandant simplement : « quelles sont mes tâches en cours ? »

Les skills lisent et écrivent dans le dossier où tu lances l'outil, et demandent ton accord avant d'écrire un fichier important. Aucun ne publie, n'envoie ni ne paie quoi que ce soit à ta place.

## Licence

Les fichiers écrits par Jeff Martini sont sous la licence des Packs (`LICENSE`) : usage libre pour toi et tes clients, pas de revente ni de redistribution. Plusieurs skills dérivent de projets libres (MIT, Apache 2.0) : ils gardent leur licence, listée dans `THIRD-PARTY-NOTICES.md`.
