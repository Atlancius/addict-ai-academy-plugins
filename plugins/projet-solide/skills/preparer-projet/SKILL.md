---
name: preparer-projet
description: Prépare un dossier de projet pour Claude Code, avec un CLAUDE.md court aux règles vérifiables et un .claude/settings.json (langue, mode de départ, interdiction de lire .env et secrets). À utiliser sur « prépare ce projet », « crée le CLAUDE.md », « règle ce dossier pour Claude ».
disable-model-invocation: true
---

# Préparer un projet pour Claude Code

À lancer dans le dossier du projet. Rien n'est écrit sans l'accord de l'utilisateur.

## 1. Regarder avant d'écrire

- Lister le dossier. Repérer comment le projet se lance (`package.json`, script, README).
- `CLAUDE.md` ou `.claude/settings.json` existe déjà : le lire, proposer des ajouts, ne jamais l'écraser.

## 2. Poser trois questions, une à la fois

1. En quelle langue Claude doit-il répondre ?
2. Quelles sont les deux ou trois règles que Claude ne peut pas deviner (la source des prix, ce qu'il ne doit jamais toucher, le test à refaire après chaque modification) ?
3. Y a-t-il des fichiers secrets (`.env`, dossier `secrets/`, clés) ?

## 3. Proposer le CLAUDE.md

Une vingtaine de lignes au plus :

```markdown
# <Nom du projet>

<Une phrase : ce que fait le projet.>

## Lancer
<La commande exacte.>

## Règles
- <Règle vérifiable 1>
- <Règle vérifiable 2>
- <Règle vérifiable 3>
```

Contrôle avant de proposer : chaque ligne dit ce que Claude ne peut pas deviner et se vérifie ; aucune règle n'en contredit une autre ; aucun mot de passe. Afficher le fichier complet, attendre l'accord, puis l'écrire.

## 4. Proposer les réglages du projet

`.claude/settings.json` :

```json
{
  "language": "french",
  "permissions": {
    "defaultMode": "manual",
    "deny": ["Read(./.env)", "Read(./secrets/**)"]
  }
}
```

Adapter la langue et la liste `deny` aux réponses. Rappeler qu'une interdiction se pose ici, en `deny` : `CLAUDE.md` n'est pas un verrou. Afficher, attendre l'accord, écrire.

## 5. Vérifier

Dire à l'utilisateur de taper `/exit`, de relancer `claude` dans le dossier, puis de demander : « Sans rien modifier, cite les règles du projet que tu as chargées. » Les règles doivent revenir sans avoir été relues dans la conversation. Sinon : `/memory` doit montrer le `CLAUDE.md` du projet, et `/status` le fichier de réglages.
