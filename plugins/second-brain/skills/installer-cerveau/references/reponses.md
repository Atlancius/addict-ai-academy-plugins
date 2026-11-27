# Format du fichier de réponses

Fichier JSON lu par `scripts/install.mjs`. L'écrire dans le dossier temporaire
du système, jamais dans le cerveau. Chemins avec `/` (aussi sous Windows).

## Modèle Formation (par défaut)

Sans `domains`, l'installateur pose le coffre de la formation : `00-moi`,
`01-projets`, `02-connaissances`, `03-references`, `90-temporaire`,
`99-archives`, boîte d'arrivée `raw/` et `INDEX.md`.

```json
{
  "name": "Cerveau de Léa",
  "owner": "Léa",
  "target": "<dossier personnel>/Documents/coffre-lea",
  "adopt": false,
  "tutoiement": true,
  "drop": { "dir": "raw", "label": "Boîte d'arrivée" },
  "sas": { "dir": "sas", "label": "Le Sas" },
  "ingest_skill": "ingere",
  "packs": ["coeur", "rituels", "meta", "projets"],
  "runtimes": { "claude": true, "codex": true, "claude_rules_copy": true },
  "git": { "enabled": true, "commit_init": true },
  "obsidian": true,
  "pii_allow": [],
  "profile": {
    "usage": "freelance design",
    "activités": ["studio de design"],
    "attentes": "capitaliser ce que j'apprends, piloter mes projets"
  },
  "communication": {
    "language": "français",
    "rules": ["Réponses courtes et directes.", "Code d'abord, explication ensuite."]
  }
}
```

Coffre déjà commencé pendant la formation : même fichier, `target` = le
dossier du coffre et `"adopt": true`.

## Autre modèle : `domains` explicites

```json
{
  "domains": [
    {
      "role": "perso", "dir": "perso", "label": "Perso",
      "owns": "Léa à titre personnel : identité, préférences, objectifs.",
      "not": "Activité, clients et connaissance générale.",
      "children": [
        { "dir": "preferences", "label": "Préférences", "owns": "Goûts, outils et façons de travailler." }
      ]
    },
    {
      "role": "pro", "dir": "business", "label": "Business",
      "owns": "Le studio de Léa : offres, clients, marketing.",
      "not": "Vie privée et savoir réutilisable.",
      "children": [
        { "dir": "clients", "label": "Clients", "owns": "Fiches clients assainies." }
      ]
    },
    {
      "role": "savoir", "dir": "savoir", "label": "Savoir",
      "owns": "Connaissance durable et sourcée, réutilisable partout.",
      "not": "Faits propres à Léa ou à son activité."
    }
  ]
}
```

## Contraintes vérifiées par l'installateur

- Exactement un domaine de rôle `perso`, `pro` et `savoir` ; au plus un de
  rôle `references`, `temporaire` et `archives` ; d'autres domaines possibles
  avec `role: "autre"`. `"search": false` exclut une route de la recherche.
- Une route `pro` nommée `…projets` (ou `"projects": true`) reçoit directement
  les fiches projet (`<slug>/projet.md`) et le portefeuille.
- `dir` : kebab-case ASCII, 41 caractères max, unique, différent de `ia`,
  `scripts` et des noms de la boîte d'arrivée et du Sas.
- Chaque domaine a `label` et `owns`.
- `ingest_skill`, `drop.dir`, `sas.dir` : kebab-case ASCII.
- `profile` : seulement des informations publiques et professionnelles.
- `pii_allow` : valeurs publiques à ne pas signaler (e-mail pro public).
- `adopt: true` : dossier existant gardé tel quel ; un conflit sur un fichier
  autre que `INDEX.md`, `README.md`, `.gitignore`, `.gitattributes`,
  `package.json`, `.obsidian/app.json` ou `log.md` arrête l'installation sans
  rien écrire.
