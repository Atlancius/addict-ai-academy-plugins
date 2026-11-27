---
name: verifier-avant-fini
description: Prouve qu'un changement marche en lançant le vrai parcours (page, commande, script) avant de dire « c'est fini », avec un verdict par critère. À utiliser après une modification, sur « vérifie », « ça marche ? », « prouve-le », ou avant de livrer.
---

# Vérifier avant de dire « fini »

Des tests verts ne prouvent pas que la fonction marche. Avant de dire « c'est fini », lance le vrai parcours au moins une fois, dans l'application qui tourne.

## 1. Écrire les critères avant de lancer quoi que ce soit

Tire-les de la demande de départ, pas du code modifié. Chaque critère s'observe et se tranche par oui ou non : « le total affiché pour freins et chambre à air est 27 € », pas « le calcul est correct ». Pas de critère écrit, pas de verdict.

## 2. Choisir l'outil selon la surface

| Ce qui a changé | Comment le vérifier |
|---|---|
| Une page web | L'ouvrir dans un vrai navigateur (navigateur intégré, ou Playwright), cliquer, lire ce qui s'affiche |
| Une commande ou un script | Le lancer avec de vraies entrées, lire la sortie et le code de retour |
| Un serveur ou une API | Une requête réelle (`curl`), lire le statut et le corps, puis les journaux du serveur |
| Un fichier produit (CSV, document) | L'ouvrir et contrôler les valeurs attendues |

Pas d'interface : replier sur la commande ou la requête directe, et dire quel repli a servi.

## 3. Un verdict par critère

- **PASS** : comportement observé, preuve citée (sortie, capture, ligne de journal).
- **FAIL** : observation contraire au critère.
- **NON PROUVÉ** : pas observé, ou seulement déduit du code.
- **BLOQUÉ** : impossible à lancer (accès, dépendance). Citer le message d'erreur.

Jamais de PASS par défaut. Le verdict global est le pire des critères ; seul un PASS global autorise « c'est fini ». L'application ne démarre pas : BLOQUÉ, jamais un PASS déduit de la lecture du code.

## 4. Règles

- Toute modification faite après la vérification l'annule : relancer.
- Trois essais au plus par critère, puis NON PROUVÉ avec ce qui a été écarté.
- Un bug à l'exécution : lire les vrais journaux avant de deviner.
- Mise en page : vérifier au moins un écran d'ordinateur et un écran de téléphone.
- Ne jamais afficher un mot de passe, un code reçu par e-mail ou une clé dans la sortie ou le rapport.

## 5. Rapport

```text
| Critère | Comment | Verdict | Preuve |
|---|---|---|---|
```

Puis les vérifications sautées, avec leur raison.
