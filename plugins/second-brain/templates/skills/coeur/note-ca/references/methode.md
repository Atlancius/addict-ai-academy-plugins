# Gabarit — fiche méthode

Méthode réutilisable tirée d'un contrôle ou d'une procédure qui a produit un
verdict vérifiable. Chemin : `{{r.savoir}}/methodes/<slug>.md`. Une méthode
propre à un seul projet de {{owner}} va dans le dossier de ce projet sous
`{{r.pro}}/`. Une méthode passe au statut « confirmé » seulement après avoir
été rejouée sur un cas connu avec le même verdict.

## Frontmatter

```yaml
type: methode
quand: "Situation précise où suivre cette méthode"
statut: a-confirmer        # a-confirmer | confirme | remplace
sources: 1
```

## Corps

````markdown
# <Verbe à l'infinitif + objet, ex. Vérifier un livrable à partir de ses références>

## Quand
Le moment où utiliser la fiche.

## Entrées
- Les éléments à avoir sous la main (documents, versions, outils datés « au AAAA-MM-JJ »).

## Étapes
1. Geste ou commande, puis résultat attendu.
2. Geste suivant.

## Contrôle
Comment conclure que le résultat est bon ; ce qui doit être signalé avant de valider.

## Sources
- [Source ou journal du premier contrôle](<lien relatif>) — version utilisée.

## Statut et dates
Statut : à confirmer · Contrôle d'origine AAAA-MM-JJ · rédaction AAAA-MM-JJ · nouvel essai AAAA-MM-JJ.

## Connexions
- [Index du coffre](<chemin relatif vers INDEX.md>) — rubrique « Méthodes ».
````

Chaque étape vient d'une source officielle ou d'une exécution constatée ; ne
jamais inventer un flag, une option ou un résultat. Après création, ajouter le
lien de la fiche dans la rubrique « Méthodes » de `INDEX.md`.
