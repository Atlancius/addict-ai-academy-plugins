# Modèles de structure

Chaque modèle garde les trois rôles (perso, pro, savoir), `ia/` et le Sas.
Seuls les noms et les sous-dossiers changent. `owns` = ce qui appartient au
dossier, en une phrase ; `not` = ce qui n'y appartient pas.

Ajoutés automatiquement par l'installateur, quel que soit le modèle :
`<perso>/identite`, `<perso>/journal` et `<perso>/revues` (pack rituels),
`<pro>/projets` (pack projets, sauf si `<pro>` est déjà le dossier des
projets), les sous-dossiers de la route savoir, et `raw/traite/`.

## Formation (recommandé)

Le coffre construit dans le tronc commun (« Ton second brain avec Obsidian ») et
dans la formation « Ton second cerveau avec Obsidian ». C'est le modèle par
défaut : un fichier de réponses sans `domains` l'installe. Pour un coffre déjà
commencé pendant la formation : ce modèle et `adopt: true`, sans renommer
aucun dossier.

```text
INDEX.md           Point de départ : projets, connaissances, méthodes, références, brouillons.
CLAUDE.md          Mode d'emploi du coffre (bloc généré en tête, ton texte conservé).
00-moi/            Toi à titre personnel : profil, journal et revues (ajouté par le plugin).
01-projets/        Un sous-dossier par projet : projet.md, missions, livrables, NOTE-REPRISE.md.
02-connaissances/  Fiches courtes et sourcées, fiches méthode, savoir réutilisable.
03-references/     Documents validés qui font foi (brief en vigueur, conventions).
90-temporaire/     Idées, brouillons et extraits de conversation en attente.
99-archives/       Versions remplacées, liées à la version en vigueur (hors recherche).
raw/               Boîte d'arrivée (Web Clipper), hors Git ; raw/traite/ garde les originaux rangés.
sas/               Dépôts à conserver et quarantaine, hors Git.
ia/                Règles, skills et workflows des agents.
```

Rôles dans le fichier de réponses : `perso` (00-moi), `pro` (01-projets),
`savoir` (02-connaissances), `references`, `temporaire`, `archives`
(`search: false`). Le détail est dans [réponses](reponses.md).

## Classique (perso et pro mélangés)

```text
perso/        Moi à titre personnel : identité, préférences, objectifs.
  preferences/   Goûts, outils, façons de travailler.
  objectifs/     Objectifs et priorités personnels.
pro/          Mon activité : entreprises, clients, offres, stratégie.
  activites/     Une fiche par activité ou marque.
  clients/       Fiches clients assainies (informations publiques seulement).
  strategie/     Positionnement, offres, plans.
savoir/       Connaissance durable et sourcée, réutilisable partout.
```

## Freelance ou entrepreneur

```text
perso/
  preferences/
  objectifs/
business/     Mon entreprise : offres, clients, ventes, marketing.
  offres/        Offres, tarifs publics, conditions générales publiques.
  clients/       Fiches clients assainies.
  marketing/     Positionnement, contenus, canaux.
  operations/    Process, outils, fournisseurs.
savoir/
```

## Créateur de contenu

```text
perso/
  preferences/
  objectifs/
creation/     Ma création : chaînes, formats, idées, partenariats.
  chaines/       Une fiche par chaîne ou réseau.
  idees/         Banque d'idées de contenus.
  formats/       Formats récurrents et leurs recettes.
  partenariats/  Marques et collaborations (sans montants).
savoir/
```

## Études

```text
perso/
  preferences/
  objectifs/
etudes/       Mes études : cours, projets, stages, candidatures.
  cours/         Une fiche par cours ou module.
  stages/        Stages et alternances (sans données privées).
  candidatures/  Candidatures et suivi.
savoir/
```

Pour l'étudiant, la route savoir porte l'essentiel des notes de cours
réutilisables ; `etudes/cours/` garde l'organisation (planning, attendus,
examens).

## Salarié

```text
perso/
  preferences/
  objectifs/
  carriere/      Compétences, parcours, objectifs professionnels personnels.
travail/      Mon poste : équipe, missions, process (rien de confidentiel).
  missions/      Missions et dossiers en cours.
  equipe/        Organisation et rôles (informations internes non sensibles).
  process/       Façons de faire de l'équipe.
savoir/
```

Rappeler au salarié : aucune donnée confidentielle de l'employeur, aucun
document interne recopié. En cas de doute, ne pas l'écrire.

## Personnalisé

Demander pour chaque rôle : nom du dossier, libellé, `owns`, `not`, puis les
sous-dossiers un par un (`dir`, `label`, `owns`). Proposer le modèle le plus
proche comme base.
