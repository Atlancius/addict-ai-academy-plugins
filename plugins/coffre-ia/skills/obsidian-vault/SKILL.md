---
name: obsidian-vault
description: "Lit, cherche, crée et édite les notes de ton coffre Obsidian par ses fichiers (wikilinks, sections, renommage sans lien cassé). À utiliser quand tu demandes de lire, chercher, ranger ou relier des notes de ton coffre."
license: MIT
---

# Obsidian vault

Vault = dossier de fichiers Markdown. Outils : lecture, recherche, écriture et édition de fichiers du runtime (Claude : Read, Grep, Glob, Edit, Write ; Codex : lecture de fichiers, `rg`, `apply_patch`).

## Chemin du vault

1. Chemin donné par l'utilisateur, sinon variable d'environnement `OBSIDIAN_VAULT_PATH`, sinon le dossier courant s'il contient un dossier `.obsidian/`.
2. Ni l'un ni l'autre : demander. Pas de chemin par défaut deviné.
3. Résoudre en chemin absolu avant tout appel (les outils de fichiers n'étendent ni `$VAR` ni `~`) ; les chemins avec espaces se passent entre guillemets en shell.

## Opérations

- **Lire** une note : outil de lecture sur le chemin absolu.
- **Lister / chercher** : motif `*.md` sous le vault ou un sous-dossier ; pour le contenu, recherche regex limitée aux `*.md`. Ignorer `.obsidian/` et `.trash/`.
- **Créer** : écrire le fichier complet (frontmatter YAML si le vault en utilise ; suivre le gabarit des notes voisines). Ne jamais écraser une note existante sans l'avoir lue.
- **Ajouter / modifier** : édition ancrée (remplacer un titre existant par lui-même plus le nouveau contenu) ; réécriture complète seulement si plus claire. Ne pas toucher au frontmatter ni aux blocs que l'on ne comprend pas.
- **Wikilinks** : `[[Nom de la note]]`, `[[Note|texte affiché]]`, `[[Note#Titre]]`. Vérifier que la cible existe (recherche par nom de fichier) avant de lier ; sinon signaler le lien comme à créer.
- **Renommer / déplacer** : chercher d'abord les `[[...]]` entrants et les mettre à jour dans la même opération.
- **Supprimer** : jamais de suppression définitive ; déplacer dans la corbeille du système (ou le dossier `.trash/` du coffre), après avoir listé ce qui sera affecté et obtenu l'accord.
