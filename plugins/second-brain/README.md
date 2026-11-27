# second-brain

Installe automatiquement ton second cerveau : un coffre Obsidian versionné qui
devient la source de vérité de Claude Code et de Codex, avec la structure de la
formation (tronc commun et « Ton second cerveau avec Obsidian »).

## Ce que tu obtiens

```text
INDEX.md           Point de départ : projets, connaissances, méthodes, références, brouillons.
CLAUDE.md          Mode d'emploi du coffre pour Claude (bloc généré, ton texte conservé). AGENTS.md pour Codex.
00-moi/            Profil, journal et revues.
01-projets/        Un dossier par projet : projet.md, livrables, NOTE-REPRISE.md.
02-connaissances/  Fiches sourcées, fiches méthode, sources, sujets, décisions.
03-references/     Ce qui fait foi.
90-temporaire/     Idées et brouillons.
99-archives/       Versions remplacées (hors recherche).
raw/               Boîte d'arrivée (Web Clipper), hors Git ; raw/traite/ garde les originaux rangés.
sas/               Dépôts à conserver et quarantaine, hors Git.
ia/                Règles, skills et workflows des agents.
scripts/brain.mjs  Moteur sans dépendance : recherche, index, contrôles, journal, branchement.
```

- Ingestion sûre : scan des fichiers, tri C0–C4, lecture réelle, vérification
  des faits, **plan proposé puis écriture après ton accord**, original rangé
  dans `raw/traite/`.
- Journal `log.md` append-only signé, Git local avec un hook qui bloque secrets,
  données privées et navigation cassée. Aucun push sans ta demande.
- Branchement de Claude Code (`~/.claude/CLAUDE.md`, `~/.claude/skills`) et de
  Codex (`~/.codex/AGENTS.md`, `~/.agents/skills`) par un bloc géré : ton
  contenu existant est conservé et sauvegardé.
- Coffre déjà commencé pendant la formation : adopté tel quel, rien n'est
  déplacé, renommé ni supprimé.

## Skills

| Où | Skills |
|---|---|
| Plugin | `installer-cerveau` (questionnaire puis installation), `reparer-cerveau` (diagnostic, mise à jour, rebranchement, cerveau déplacé, débranchement) |
| Coffre, pack cœur | skill d'ingestion (`ingere` par défaut, nom au choix), `note-ca`, `cherche-cerveau`, `maj-index`, `ajoute-log`, `audit-cerveau`, `nouveau-dossier` |
| Coffre, pack rituels | `journal-du-jour`, `revue-hebdo`, `capture`, `bilan-mensuel` |
| Coffre, pack méta IA | `cree-skill`, `rapatrie-ia`, `sync-ia`, `usage-ia` |
| Coffre, pack projets | `doc-projet`, `fiche-projet`, `portefeuille` |

Les skills du coffre vivent dans `ia/skills/` : le coffre reste autonome si le
plugin est désinstallé.

## Démarrer

Après l'installation du plugin et un redémarrage de Claude Code ou Codex :
« installe mon second cerveau ». Prérequis : Node.js 18 ou plus (ou Bun), Git
recommandé. Windows, macOS et Linux.

## Vérifier le plugin

```bash
node tests/recette.mjs
```

Recette de bout en bout dans un dossier temporaire, avec un faux dossier
personnel (`SECOND_BRAIN_HOME`) : installation, modèle de la formation, coffre
adopté, branchement, rapatriement, journal, sécurité, recherche, mise à jour,
débranchement. `RECETTE_DIR=<dossier>` choisit où la lancer.
