# CLAUDE.md — Instructions transitoires RC-LOT-03 (qualification de la V1)

> Statut : transitoire. Valable uniquement pendant RC-LOT-03, sur la branche `refactor-v2`.
> Remplace intégralement le CLAUDE.md V1, qui reste accessible depuis le tag `v1-baseline`
> et depuis `main`. Sera remplacé à l'entrée de RC-LOT-04 (PREP-06).

## 1. Mission du dépôt pendant RC-LOT-03
- L'unique objet de travail est la **qualification de la V1** telle que figée par le tag
  `v1-baseline` (commit 7106c66). Aucune conception ni implémentation de la V2 n'est autorisée.
- Livrable attendu : rapport de qualification V1 (nom et contenu : rapport RC-LOT-02, § 12.8).

## 2. Autorité documentaire
- Décisions V2 et arbitrages préparatoires : `docs/RC-LOT-02-registre-arbitrages.md`.
- Arbitrages validés pendant RC-LOT-03 :
  `docs/RC-LOT-03-registre-arbitrages.md`.
- Spécifications historiques V1 (objet qualifié, non cible V2) : `docs/04E-…-v0_3.md`,
  `docs/06B-…-v0_2.md`, lues au tag `v1-baseline`.
- Rapports historiques (`docs/lots/RC-LOT-01-audit.md`, rapport de consolidation RC-LOT-02) :
  non normatifs ; ils ne créent aucune exigence (GOV-09).
- Toujours distinguer : (a) règle ou comportement historique V1 ; (b) décision cible V2.
  Une règle V1 n'est jamais une exigence V2 du seul fait d'exister ; une décision V2 n'est
  jamais un critère de conformité de la V1.
- `docs/MIGRATION-NOTES.md` n'est pas une source d'adresses opérationnelles (SOT-03).
- Ce fichier référence les documents applicables sans en dupliquer le contenu (GOV-11).

## 3. Gouvernance humaine
- Aucune décision architecturale sans validation humaine (GOV-01).
- Toute contradiction documentaire est signalée ; les actions concernées sont suspendues (GOV-02).
- Aucune exigence n'est inventée pour combler une lacune (GOV-03).
- QO-17 à QO-20 restent ouvertes : ne les traiter ni comme supprimées ni comme reconduites.
- La clôture du lot relève exclusivement du responsable (GOV-10).

## 4. Discipline Git
- Interdictions permanentes : Claude ne réalise aucun commit, tag, push, merge, rebase, reset,
  restore ni clean (GOV-04, GIT-05).
- Claude est autorisé à exécuter les commandes Git de consultation. Toute opération modifiant
  l'index, les références Git, l'historique ou l'état du dépôt par l'intermédiaire de Git relève
  du responsable, sauf autorisation humaine explicite et compatible avec les interdictions
  permanentes de GOV-04 et GIT-05.
- La modification directe des fichiers expressément autorisés par une mission reste possible.
  Elle ne vaut pas autorisation d'effectuer une opération Git modificatrice.
- Le tag `v1-baseline` est immuable (GIT-03). Aucun fichier n'est modifié sur `main`.
- Aucun composant historique de la V1 ne doit être modifié pendant RC-LOT-03 : code, playbooks,
  rôles Ansible, templates, schémas, inventaires, déclarations, tests historiques, configuration
  CI historique. Les éventuels scripts, fixtures et outils supplémentaires nécessaires à la
  qualification doivent être distincts des composants historiques et faire l'objet d'une
  autorisation dans la mission correspondante.
- Le remplacement autorisé de CLAUDE.md sur `refactor-v2` et la production des livrables de
  qualification sont des actions documentaires distinctes de cette protection.

## 5. Méthode de travail
- Respect strict du périmètre du lot et de la mission (GOV-05).
- Aucun composant historique de la V1 ne doit être modifié pendant RC-LOT-03. Les éventuels
  scripts, fixtures et outils de qualification sont distincts des composants historiques et
  autorisés par la mission correspondante (voir section 4).
- Ne corriger **aucun** défaut historique pendant la qualification : un défaut est constaté,
  documenté et classé, jamais corrigé, et jamais transformé en exigence de non-régression.
- Ne pas produire ni intégrer de corpus de référence persistant avant la résolution de QO-30.
  Les déclarations historiques peuvent être analysées hors ligne conformément à PREP-03, sans
  modification ni duplication permanente non autorisée.
- Classer chaque constat selon les six catégories du rapport RC-LOT-02, § 12.2.
- Les données historiques ne sont pas corrigées pour les besoins de la qualification (SOT-02).

## 6. Sécurité opérationnelle
- Tests opérationnels exclusivement dans le laboratoire autorisé : VM temporaires du Tuxedo,
  avec des données de laboratoire isolées et fictives (SOT-04, EXT-06).
- Les déclarations historiques ne servent qu'hors ligne (corpus de référence) ; jamais pour
  déclencher une convergence vers une infrastructure réelle (PREP-03).
- Aucune intervention sur une infrastructure réelle, en particulier aucun accès, même en
  lecture seule, aux proxies Lavallée (PREP-05, GOV-06). Aucun playbook contre
  `inventories/staging/` ou `inventories/production/`.

## 7. Qualification
- Chaque conclusion est appuyée par une preuve reproductible : commande, sortie, version
  des outils, commit qualifié (GOV-07).
- Distinguer : observé, démontré, annoncé mais non démontré, défaut, nouvelle garantie V2,
  comportement abandonné par arbitrage.

## 8. Rapports de mission
- Exposer les défauts, limites, hypothèses et décisions non validées (GOV-08).
- Indiquer ce qui n'a pas été vérifié et pourquoi.
- Terminer par `git status --short` et un contrôle explicite des fichiers non suivis.
