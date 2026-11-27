# Gabarit — fiche sourcée

Une question, une fiche : une réponse courte que l'on peut vérifier en
remontant au passage qui la justifie. Chemin : `{{r.savoir}}/<slug>.md`, ou
le dossier du projet sous `{{r.pro}}/` pour une réponse propre à un projet.
Le titre est la question.

## Frontmatter

```yaml
type: fiche
statut: confirme           # confirme | a-confirmer | remplace
date_source: AAAA-MM-JJ    # quand le document a établi l'information
date_controle: AAAA-MM-JJ  # quand la fiche a été comparée au passage
```

`created` reste la date de rédaction de la fiche : les trois dates répondent à
trois questions différentes.

## Corps

````markdown
# <Question, ex. Quand remettre le livrable ?>

Contenu — <réponse en quelques lignes>.
Portée — <cas couverts par la réponse : version, étape, condition>.
Sources — [<Document v1>](<lien relatif>), rubrique <titre> (page <n> pour un PDF).
Statut — <confirmé après comparaison | à confirmer : qui doit trancher | remplacé par …>.
Dates — Source AAAA-MM-JJ · fiche AAAA-MM-JJ · contrôle AAAA-MM-JJ.
Liens — [Index du coffre](<chemin relatif vers INDEX.md>).
````

- **confirmé** : la source établit la réponse et la fiche a été comparée au passage.
- **à confirmer** : la décision est ouverte ou la donnée manque ; citer le
  passage qui la laisse ouverte et la personne ou le rôle qui doit trancher.
- **remplacé** : une autre version fait foi ; lier la fiche ou la référence en
  vigueur, et garder l'ancienne version{{#if r.archives}} dans `{{r.archives}}/`{{/if}}.

Un calcul garde son opération et ses conditions. Après création, ajouter le
lien dans la rubrique « Connaissances » de `INDEX.md`.
