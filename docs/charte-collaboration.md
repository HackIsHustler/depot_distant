# Charte de Collaboration Git

Ce document définit les règles de travail en équipe sur ce dépôt afin de maintenir un historique clair et un code stable.

## 1. Gestion des branches

* **`main`** : branche principale protégée. Le code doit toujours y être fonctionnel. Aucun push direct n'est autorisé.
* **`feature/<nom-tache>`** : nouvelle fonctionnalité (ex. `feature/charte-collaboration`).
* **`fix/<nom-bug>`** : correction de bug (ex. `fix/erreur-login`).
* **`docs/<nom-doc>`** : ajout ou mise à jour de documentation.

## 2. Conventions de commits

Chaque commit doit être **atomique** (un seul changement logique) et utiliser un préfixe explicite :

* `feat:` nouvelle fonctionnalité
* `fix:` correction de bug
* `docs:` documentation uniquement
* `refactor:` réorganisation du code sans changement de comportement

Exemple : `docs: ajouter les règles de nommage des branches`

## 3. Pull Requests et revues de code

* Toute modification passe par une Pull Request (PR) vers `main`.
* Le titre et la description de la PR doivent résumer clairement les changements.
* Au moins une revue et validation est requise avant la fusion (`merge`).
* La branche source est supprimée après la fusion.