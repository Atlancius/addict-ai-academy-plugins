---
name: un-trois-un
description: Présente une décision en 1-3-1 (un problème, trois options avec pour et contre, une recommandation avec définition de fini et plan). À utiliser sur « 1-3-1 », « donne-moi des options » ou un choix aux compromis réels.
license: MIT
---

# Règle 1-3-1

Utiliser seulement sur demande explicite (« 1-3-1 », « donne-moi des options ») ou quand plusieurs approches aux compromis réels existent. Pas pour une question à réponse évidente, un débogage ou un choix déjà fait.

## Format

1. **Problème** : une phrase sur la décision ou le résultat voulu, le quoi sans le comment ni technologie. Un « et » = deux problèmes.
2. **Options** : exactement trois (A, B, C), stratégies réellement différentes, chacune avec pour et contre.
3. **Recommandation** : une option, la raison selon le contexte et les priorités de l'utilisateur, sans esquive.
4. **Définition de fini** : critères concrets et vérifiables de l'option recommandée.
5. **Plan** : étapes d'exécution, avec commandes ou actions précises.

Si l'utilisateur choisit une autre option, réviser recommandation, définition de fini et plan.

Rester court : pas de reformulation de la demande. Vérifier avant d'envoyer : une phrase de problème, trois options avec pour/contre, une seule recommandation, DoD et plan alignés dessus.

## Exemple

Demande : « 1-3-1 pour rejouer les appels qui échouent sur notre client d'API. »

**Problème :** les appels aux services externes échouent par intermittence sous charge et doivent être rejoués proprement.

- **A. Backoff exponentiel avec jitter dans un utilitaire partagé.** Pour : simple, une seule implémentation. Contre : pas de circuit breaker, l'appelant attend.
- **B. Bibliothèque de retry en décorateur par endpoint.** Pour : réglable par endpoint, circuit breaker intégré. Contre : dépendance, flux de contrôle masqué.
- **C. Retry asynchrone par file avec dead letter.** Pour : non bloquant, rejouable. Contre : complexe, backend de file requis.

**Recommandation :** A. Le volume ne justifie pas une file ; l'utilitaire couvre le mode de panne sans dépendance.

**Fini quand :** 429/502/503/504 rejoués 3 fois max avec backoff et jitter ; tous les appels externes passent par l'utilitaire ; chaque retry est loggé ; tests sur épuisement, succès immédiat, échec puis succès.

**Plan :** 1. créer l'utilitaire configurable. 2. Ajouter le jitter. 3. Envelopper les appels du client. 4. Tester chaque scénario avec des réponses HTTP simulées.
