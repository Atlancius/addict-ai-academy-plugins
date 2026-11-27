---
name: tests-d-abord
description: "Impose rouge, vert, refactor : le test qui échoue d'abord, le code minimal, le nettoyage sur vert. À utiliser pour une nouvelle fonction, la correction d'un bug (test de régression) ou un refactor qui change le comportement."
license: MIT
---

> `${CLAUDE_SKILL_DIR}` = ce dossier (Codex : le dossier qui contient ce SKILL.md). Les références se lisent comme des fichiers.

# Test-Driven Development

Le test s'écrit avant le code et on le voit échouer. Sans l'échec observé, on ne sait pas ce que le test vérifie.

Les règles de test du dépôt (runner, mocks, commandes CI) restent celles de son `CLAUDE.md` ou de son `AGENTS.md`. Ce skill ne fait qu'imposer l'ordre.

## Loi

```
AUCUN CODE DE PRODUCTION SANS TEST QUI ÉCHOUE D'ABORD
```

Code écrit avant le test : le retirer (corbeille si c'est un fichier entier) et repartir des tests. Pas de « référence » gardée, pas d'adaptation.

Portée : feature, bugfix, changement de comportement, refactor de logique. Hors portée (demander à l'utilisateur en cas de doute) : prototype jetable, code généré, config, composant UI simple, CSS, types.

## Cycle (une itération par comportement)

Checklist à copier :

```
- [ ] Lire un test existant du dépôt (runner, utils, fixtures)
- [ ] Lister les comportements en tests à faire (todo)
- [ ] RED : un test, un comportement
- [ ] Voir l'échec, pour la bonne raison
- [ ] GREEN : le code minimal
- [ ] Voir le test passer, puis les tests affectés
- [ ] REFACTOR sur vert uniquement
- [ ] Comportement suivant
```

1. **RED** : un seul comportement, nom qui décrit ce comportement (« et » dans le nom : scinder), vrai code, mocks seulement aux frontières (réseau, horloge, aléa). Bugfix : le test reproduit d'abord le bug.
2. **Vérifier RED** (obligatoire) : lancer ce test seul. Il doit échouer parce que la fonctionnalité manque, pas sur une faute de frappe ni une erreur d'import. Il passe tout de suite : il teste un comportement existant, le corriger. Il est en erreur : corriger l'erreur, relancer jusqu'à l'échec attendu.
3. **GREEN** : le plus simple qui passe (valeur en dur, copie, doublon permis), rien au-delà du test. Les cas suivants se triangulent par d'autres tests.
4. **Vérifier GREEN** (obligatoire) : le test passe, puis les tests affectés, sortie propre. Test rouge : corriger le code, pas le test. Régression ailleurs : la corriger maintenant.
5. **REFACTOR** après vert seulement : dédoublonner, renommer, extraire, sans nouveau comportement. Un test casse : annuler et faire un pas plus petit. Le code de test reçoit les mêmes exigences de lisibilité ; la duplication dans un test reste admise si elle clarifie l'intention.

Ne jamais supprimer, affaiblir ni `skip` un test pour faire passer la build : le test est faux (le corriger avec la raison) ou le code est faux.

## Lancer les tests ciblés

Uniquement des commandes non interactives (pas de watch) ; lire `package.json` pour le nom des scripts CI.

| Runner | Un test |
|---|---|
| Vitest | `vitest run chemin/fichier.test.ts -t "nom du test"` |
| Node test | `node --test --test-name-pattern "nom" chemin/fichier.test.ts` |
| pytest | `pytest chemin/test_x.py::test_nom -v` |
| cargo | `cargo test nom_du_test` |

Marquer les tests à venir : `it.todo` (Vitest, Node test), `#[ignore]` (Rust), `pytest.skip`/`xfail` avec raison. `it.only` ne doit jamais être commité ; en Node test il exige `--test-only`.

## Rationalisations refusées

| Excuse | Réponse |
|---|---|
| « Trop simple pour un test » | Le test prend 30 secondes. |
| « Je teste après » | Un test écrit après passe immédiatement : il ne prouve rien et suit l'implémentation. |
| « Déjà testé à la main » | Pas de trace, non rejouable. |
| « Supprimer X heures de code est du gâchis » | Coût irrécupérable : le gâchis est de garder du code non vérifié. |
| « Je garde le code comme référence » | C'est du test-après. |
| « Il faut d'abord explorer » | Explorer, jeter, puis démarrer en TDD. |
| « Test difficile à écrire » | L'interface est trop difficile à utiliser : la simplifier. |

Signaux d'arrêt (supprimer et recommencer) : code avant test, test qui passe du premier coup, échec inexpliqué, tests « ajoutés plus tard », « juste cette fois ».

## Bloqué

| Problème | Action |
|---|---|
| Ne sait pas tester | Écrire d'abord l'assertion de l'API rêvée ; demander à l'utilisateur. |
| Test énorme | Interface trop complexe : la simplifier. |
| Tout à mocker | Code trop couplé : injecter les dépendances. |
| Setup énorme | Extraire des helpers, sinon simplifier le design. |

## Fin

- [ ] Chaque nouvelle fonction a un test vu rouge puis vert pour la bonne raison
- [ ] Code minimal, tous les tests verts, sortie sans warning
- [ ] Cas limites et erreurs couverts ; assertions précises (pas de `toBeTruthy()`)

Case non cochable : TDD non suivi, reprendre. Pour déléguer l'implémentation (sous-agent Agent côté Claude, `spawn_agent` côté Codex), écrire « TDD strict, test rouge vu avant tout code » dans la consigne.

Exemples runner par runner : [references/runners.md](references/runners.md).
