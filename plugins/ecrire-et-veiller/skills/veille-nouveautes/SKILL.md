---
name: veille-nouveautes
description: Repère ce qui est nouveau depuis le dernier passage dans un flux RSS ou Atom, une API JSON ou un dépôt GitHub, grâce à un fichier de repère. À utiliser sur « surveille X », « préviens-moi quand X change », ou dans une tâche planifiée de veille.
license: MIT
---

# Veille des nouveautés

Convention de chemins : `${CLAUDE_SKILL_DIR}` = dossier de ce skill (Codex : le dossier qui contient ce SKILL.md). Python 3 standard uniquement, aucune dépendance.

Trois scripts qui impriment seulement les nouveautés (Markdown : `## titre`, URL, extrait optionnel) ; stdout vide = rien de neuf. Ils détectent, ils ne planifient pas : la cadence vient d'une tâche planifiée (Claude Desktop, `/loop` ou `/schedule` dans Claude Code, automatisation dans Codex).

| Script | Source | Clé de dédoublonnage |
|---|---|---|
| `watch_rss.py` | flux RSS 2.0 ou Atom | `guid` / `id` |
| `watch_http_json.py` | endpoint JSON renvoyant une liste | `--id-field` (défaut `id`) |
| `watch_github.py` | issues, pulls, releases, commits d'un dépôt, ou `--search` | `id` / `sha` |

## Utilisation

```bash
python3 ${CLAUDE_SKILL_DIR}/scripts/watch_rss.py --name hn --url https://news.ycombinator.com/rss --max 5 [--with-summary]
python3 ${CLAUDE_SKILL_DIR}/scripts/watch_github.py --name mon-repo --repo owner/name --scope issues [--with-body]
python3 ${CLAUDE_SKILL_DIR}/scripts/watch_http_json.py --name api --url https://api.example.com/events --id-field event_id --items-path data.events [--header "Authorization: Bearer $TOKEN"]
```

- `--name` : identifiant du watcher (lettres, chiffres, `-`, `_`) ; un nom = un fichier d'état.
- GitHub : `GITHUB_TOKEN` (ou `GH_TOKEN`) lu dans l'environnement, jamais en argument ; sans jeton, 60 requêtes/h.
- Jeton d'API pour `--header` : variable d'environnement, jamais écrit en dur dans une commande planifiée.

## Comportement

- Premier passage : enregistre une base de référence et n'émet rien. Pour un premier résumé, mettre le fichier d'état à la corbeille après coup.
- Ensemble d'IDs borné à 500 (fichier écrit de façon atomique) ; à relever pour un flux très actif.
- Erreur réseau, HTTP ou JSON : message sur stderr, code de sortie 2.
- État : `$WATCHER_STATE_DIR`, sinon `${XDG_STATE_HOME:-~/.local/state}/polling-watchers/<name>.json`. Choisir un dossier inscriptible par le bac à sable de l'agent.

## Planifier

1. Lancer le script une fois à la main (baseline), puis une seconde fois pour vérifier le silence.
2. Planifier une tâche du type : « exécute `<commande>` ; si elle imprime quelque chose, résume et préviens ; sinon ne dis rien ».
3. Notification vers un tiers (message, e-mail) : seulement avec l'accord de l'utilisateur.

## Watcher sur mesure

Importer `_watermark.py` (`Watermark.load(nom)`, `filter_new(items, id_key=…)`, `save()`, `format_items_as_markdown`) comme dans les trois scripts : charger, récupérer, comparer, sauver, émettre. Ne jamais imprimer d'en-tête quand il n'y a rien de neuf.
