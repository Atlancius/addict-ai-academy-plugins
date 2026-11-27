---
name: essai-jetable
description: "Valide une idée par des essais jetables avant de construire : faisabilité, comparaison A contre B, inconnues. À utiliser sur « essaie d'abord », « est-ce possible », « prototype rapide », « avant de m'engager sur X »."
license: MIT
---

# Essai jetable (spike)

Convention de chemins : `${CLAUDE_SKILL_DIR}` = dossier de ce skill (dans Codex : le dossier qui contient ce SKILL.md). Question à l'utilisateur = chat (Codex) ou AskUserQuestion (Claude Code). Sous-agents : outil Agent (Claude Code) ou `spawn_agent` (Codex).

Un spike répond à une question de faisabilité par du code jetable. Il est détruit une fois la dette payée.

À ne pas faire en spike : réponse trouvable dans la doc ou le code (chercher, ne pas construire) ; chemin de production (faire un plan) ; idée déjà validée (implémenter).

## Boucle

Décomposer → rechercher → construire → verdict ; itérer sur les constats.

1. **Décomposer** en 2 à 5 questions de faisabilité indépendantes, présentées en tableau (n°, nom, Given/When/Then observable, risque). Le spike le plus susceptible de tuer l'idée passe en premier. Deux approches pour la même question = spikes `002a`, `002b`. Une seule idée claire : un seul spike, sans tableau.
2. **Aligner** (plusieurs spikes) : faire valider ordre et périmètre avant tout code.
3. **Rechercher** juste assez pour choisir l'approche (doc officielle via `find-docs`, versions installées, état de maintenance) ; sauter pour de la logique pure sans dépendance. Choisir, dire pourquoi.
4. **Construire** un dossier autonome par spike dans `spikes/NNN-nom/` avec `README.md` et le code. Préférer ce que l'utilisateur peut essayer : CLI, page HTML minimale, petit serveur, test avec assertions lisibles. Valeurs en dur ; pas de bundler, Docker, fichiers d'env ni config tant que la question ne l'exige pas. Deux approches lourdes en parallèle : un sous-agent par approche, chacun rend son verdict.
5. **Verdict** : pas de « ça marche » après un seul cas nominal ; tester les cas limites et suivre les surprises.

## Verdict (fin du README de chaque spike)

```markdown
## Verdict: VALIDATED | PARTIAL | INVALIDATED
### Ce qui marche
### Ce qui ne marche pas
### Surprises
### Recommandation pour la vraie construction
```

VALIDATED = oui, preuve à l'appui. PARTIAL = oui sous conditions listées. INVALIDATED = non, raison donnée : c'est un spike réussi.

Comparaison : tableau tête-à-tête (qualité, installation, performance, limites) puis gagnant et condition de bascule.

## Spike suivant

Si des spikes existent et que l'utilisateur demande quoi explorer : parcourir `spikes/` et proposer 2 à 4 candidats en Given/When/Then — risques d'intégration entre spikes validés séparément, hypothèses de format entre sorties et entrées, capacités supposées non prouvées, autres angles pour les PARTIAL et INVALIDATED.

## Fin

Le code reste jetable : un spike qui demande deux jours de nettoyage était mal cadré. Rendre les verdicts et la décision à prendre ; ne pas intégrer le code du spike en production sans le réécrire.

Adapté de `/gsd-spike` (gsd-build/get-shit-done, MIT, Lex Christopherson) via hermes-agent (Nous Research, MIT).
