# Boîte d'arrivée

Pose ici tout ce que tu veux faire entrer dans ton coffre : page clippée
(Obsidian Web Clipper, dossier `{{drop.dir}}`), note prise à la volée, PDF,
transcription, export, fichier `.url`. Puis demande à Claude ou Codex :
« {{ingest}} ».

- Ce dossier n'est **jamais** versionné par Git ni lu par la recherche.
- Rien n'est lu en dehors du skill `{{ingest}}`, qui scanne d'abord chaque
  fichier (archives, exécutables, fichiers piégés : bloqués sans être ouverts),
  puis te propose un plan et attend ton accord avant d'écrire.
- Ne dépose jamais de mot de passe, relevé bancaire, pièce d'identité ou
  document de santé : ils seront bloqués et resteront ici, à traiter hors du
  coffre.
- Une fois rangé et commité, l'original part intact dans `traite/`, jamais
  supprimé.
- `demandes/` est réservé à un agent (demandes à préparer) : le skill
  `{{ingest}}` ne le lit pas sauf si tu le nommes.
