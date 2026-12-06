# RC-LOT-03 — Registre des arbitrages

## Métadonnées

| Champ | Valeur |
| --- | --- |
| Lot | RC-LOT-03 — Qualification du moteur V1 |
| Document | Registre des arbitrages et décisions de RC-LOT-03 |
| Mission | RC-03-M02 |
| Date de validation | 2026-12-06 |
| Autorité de validation | Responsable du projet |
| Rédacteur | Claude (consolidation, sans pouvoir de décision) |
| Référence historique | Tag `v1-baseline` (objet tag `611f91bb8dae05291085e243f334851a9bd965ba`, commit `7106c6628cc07da8bb8a5861e6390960d2d23900`) |
| Référence documentaire | `docs/RC-LOT-02-registre-arbitrages.md` et `docs/RC-LOT-02-rapport-consolidation.md` (lot RC-LOT-02 clôturé) |
| Branche de rédaction | `refactor-v2`, HEAD `784f678b28ad71677c7bbd5cb5925ef0b9addf07` |
| Statut du document | Proposé (r1). Sa validation finale relève exclusivement du responsable du projet |
| Révision r1 | 2026-12-06 — mission RC-03-M02-R1, à la suite de la revue du livrable RC-03-M02 : correction rédactionnelle OBS-M02-01 (critères d'acceptation de RC-03-M01, § 1) ; intégration de l'arbitrage complémentaire OBS-M02-02, option C, et des règles CORP-11 à CORP-15 (§ 3) ; intégration et application d'OBS-M02-03, option B (référence documentaire dans `CLAUDE.md`, § 4). QO-30 (option C) et les règles CORP-01 à CORP-10 sont conservées à l'identique |

## Règles de lecture

1. Seuls les champs **Statut**, **Option retenue**, **Décision validée** et **Règles normatives validées** ont valeur d'exigence. Les autres sections (contexte, conséquences, cohérence, points restant à spécifier) sont des analyses non normatives. Elles n'ajoutent aucune exigence.
2. Ce registre complète le registre RC-LOT-02 sans le modifier. Les décisions architecturales, arbitrages préparatoires et compléments validés de RC-LOT-02 restent applicables.
3. Les documents de RC-LOT-02 conservent leur rédaction de clôture, où QO-30 apparaît comme « ouverte ». Pour QO-30, ce registre fait foi à compter du 2026-12-06.
4. Les rapports historiques restent non normatifs (GOV-09).

---

## 1. Clôture de RC-03-M01 — Mise en place de la gouvernance transitoire

Section factuelle (constat).

| Élément | Valeur |
| --- | --- |
| Statut | **Clôturée sans réserve** |
| Date | 2026-12-06 |
| Commit de gouvernance | `784f678b28ad71677c7bbd5cb5925ef0b9addf07` (`refactor-v2`) |
| Objet | Remplacement intégral de `CLAUDE.md` par les instructions transitoires validées (PREP-06, complément validé OBS-R2-11, option B ; rapport RC-LOT-02, § 9.3 et § 9.4) |
| Critères d'acceptation | Huit critères d'acceptation satisfaits (CA-M01-01 à CA-M01-08). Les huit contrôles techniques M01-04 ont également été réalisés avec succès. |
| Contrôle indépendant | Comparaison indépendante du fichier `CLAUDE.md` avec le § 9.4 réussie |
| Empreinte SHA-256 de `CLAUDE.md` | `4ba1b97010f07315b3a9a56a639ac341fdc99ca968df465c3abbbde1d70e13e7` |

---

## 2. QO-30 — Corpus historique V1 et données de test

- **Statut :** VALIDÉ — RÉSOLU
- **Option retenue :** C — Reconstruction à la demande et fixtures fictives.
- **Date de validation :** 2026-12-06
- **Autorité de validation :** responsable du projet
- **Contexte (non normatif) :** QO-30 a été ouverte en RC-LOT-02 (rapport, § 10, COH-16). Elle portait sur l'emplacement et la nature du corpus de référence V1 envisagé par la proposition PA-03, c'est-à-dire la configuration Caddy rendue par la V1 pour les deux registres historiques. Les arbitrages antérieurs autorisaient l'usage hors ligne des déclarations historiques (PREP-03), mais sans fixer où et sous quelle forme ce corpus serait conservé. Ces déclarations contiennent des données réelles de Lavallée (domaines, adresses privées). PREP-03-BIS interdit tout inventaire opérationnel dans le dépôt du moteur (EXT-02) et impose des données fictives pour les tests opérationnels (EXT-06). Le risque RA-16 était classé « à arbitrer » en attente de cette décision.
- **Décision validée :**

  Le corpus historique V1 est reconstruit à la demande à partir du tag `v1-baseline`.

  Les données historiques sont utilisées temporairement pour la qualification hors ligne, sans modification ni anonymisation.

  Aucune copie permanente supplémentaire du corpus historique réel n'est intégrée au dépôt du moteur générique.

  Les tests permanents de la V2 reposent sur des fixtures fictives construites à partir des garanties fonctionnelles retenues.

### 2.1 Règles normatives validées

- **CORP-01** : Le tag `v1-baseline` constitue la source permanente du corpus historique V1.
- **CORP-02** : Les déclarations historiques sont extraites temporairement pour les besoins de qualification.
- **CORP-03** : Les données historiques ne sont ni corrigées ni anonymisées lors de leur qualification.
- **CORP-04** : Aucune copie permanente supplémentaire du corpus réel n'est intégrée au dépôt du moteur générique.
- **CORP-05** : Les rapports de qualification conservent les preuves, les résultats et les procédures de reproduction nécessaires.
- **CORP-06** : Les tests permanents de la V2 utilisent exclusivement des données fictives.
- **CORP-07** : Les fixtures V2 sont construites à partir des garanties fonctionnelles retenues, et non par reproduction systématique du corpus V1.
- **CORP-08** : Les tests dynamiques en laboratoire utilisent exclusivement des données fictives et une infrastructure isolée.
- **CORP-09** : La comparaison avec les déclarations opérationnelles Lavallée relève de RC-LOT-08.
- **CORP-10** : Aucun défaut historique ne devient une exigence de non-régression.

### 2.2 Conséquences non normatives

Cette section est une analyse de consolidation. Elle n'ajoute aucune exigence.

**Qualification statique V1** (analyse et rendu hors ligne) :

- Les déclarations, templates et rendus V1 sont lus ou reconstruits depuis `v1-baseline` (CORP-01, CORP-02), dans l'espace de qualification isolé prévu par PREP-02.
- Les données sont qualifiées telles quelles. Les écarts connus (OBS-04, OBS-05) ne sont pas corrigés (CORP-03, SOT-02).
- Le rendu V1 n'est pas conservé comme corpus dans le dépôt (CORP-04). Les rapports en conservent les preuves, les résultats et la procédure de reproduction (CORP-05). Toute personne peut ainsi régénérer le même rendu à partir du tag.

**Qualification dynamique V1** (convergence sur VM temporaire) :

- Les convergences de laboratoire utilisent exclusivement des données fictives sur une infrastructure isolée (CORP-08). Les déclarations historiques réelles ne servent jamais à une convergence, ce qui est conforme à PREP-03 et à SOT-04.
- Les comportements observés (installation, idempotence, reload, transaction, `--check`, priorité des routes) sont donc établis sur des déclarations fictives. Leur portée doit être indiquée dans le rapport de qualification.

**Référentiel de non-régression V2** :

- Les tests permanents de la V2 reposent sur des fixtures fictives (CORP-06). Ces fixtures traduisent les garanties fonctionnelles retenues (rapport RC-LOT-02, § 12.5) et ne recopient pas les déclarations V1 (CORP-07).
- Les défauts historiques (catégorie C4 du rapport RC-LOT-02, § 12.2) n'entrent pas dans ce référentiel (CORP-10).
- La décision est cohérente avec EXT-05 (aucune référence à une infrastructure dans le moteur) et EXT-06 (données de test fictives).

**Migration Lavallée** :

- La comparaison avec les déclarations opérationnelles de Lavallée relève de RC-LOT-08 (CORP-09), en cohérence avec PREP-05 et SOT-05.
- Le rendu V1 de référence reste reconstructible à la demande depuis `v1-baseline`. Il pourra donc servir de base de comparaison au moment de la migration.
- **La résolution de QO-30 ne démontre pas, à elle seule, l'équivalence de la future migration.** La méthode de migration et le critère d'équivalence restent ouverts (QO-13). Les modalités de comparaison sémantique des configurations Caddy V1 et V2 ne sont pas arbitrées (§ 2.3). La vérification opérationnelle de Lavallée relève de RC-LOT-08.

**Traitement de RA-16 et limites de la résolution de RT-03** :

- **RA-16** (données réelles de Lavallée conservées dans le dépôt du moteur au titre du corpus) : l'arbitrage interdit toute copie permanente **supplémentaire** (CORP-04). Le risque est donc traité pour ce qui concerne le corpus.
- **L'arbitrage ne supprime pas les données historiques déjà présentes dans Git.** Les déclarations et inventaires V1 restent dans `v1-baseline`, dans l'historique, et à ce jour dans les arborescences `registry/` et `inventories/` des branches `main` et `refactor-v2`. Les rapports RC-LOT-01 et RC-LOT-02 versionnés citent aussi des adresses privées. Le retrait de ces arborescences de la branche V2 relève de la planification existante (PREP-03-BIS, EXT-02 ; matrice d'impact du rapport RC-LOT-02, § 5.5). Il n'est ni avancé ni modifié par cette décision.
- **RT-03** (migration non équivalente faute de référence) : la référence V1 est désormais garantie comme reconstructible à partir d'une source permanente (CORP-01). RT-03 n'est cependant **que partiellement traité** : la méthode d'équivalence (QO-13), la comparaison sémantique et la vérification opérationnelle (RC-LOT-08) restent à établir.

### 2.3 Points restant à spécifier

QO-30 n'arbitre pas les éléments suivants. Aucune décision n'est prise à leur sujet :

- l'arborescence des fixtures ;
- le framework de test ;
- le format de conservation des preuves et des résultats ;
- la méthode et les scripts d'extraction ;
- les modalités de comparaison sémantique des configurations Caddy V1 et V2.

*(r1)* Pour la conservation des preuves, les **principes** sont désormais validés par l'arbitrage complémentaire OBS-M02-02 (règles CORP-11 à CORP-15, § 3). Le **format concret** de conservation des preuves et des résultats reste à spécifier.

### 2.4 Cohérence avec les dispositions antérieures (analyse)

| Disposition | Rapport avec QO-30 option C | Appréciation |
| --- | --- | --- |
| PREP-03 (SOT-01, SOT-02, SOT-04 ; usage hors ligne autorisé, jamais pour une convergence réelle) | CORP-01 reprend SOT-01. CORP-03 reprend et étend SOT-02. CORP-08 reprend SOT-04. L'usage reste hors ligne | Cohérent |
| PREP-03-BIS (EXT-02, EXT-05, EXT-06 ; corpus à ne pas confondre avec un inventaire) | CORP-04 évite toute copie permanente supplémentaire de données réelles dans le moteur. CORP-06 et CORP-08 appliquent EXT-06 | Cohérent |
| PREP-05 (inventaire Lavallée en RC-LOT-08) | CORP-09 renvoie la comparaison opérationnelle à RC-LOT-08 | Cohérent |
| COH-16 (question sur l'emplacement et la forme du corpus) | Tranché : aucune copie permanente, reconstruction à la demande, données ni corrigées ni anonymisées | Résolu |
| PA-03 (proposition de produire un corpus de référence en RC-LOT-03) | La proposition reste utilisable sous la forme d'un rendu reconstruit à la demande et documenté (CORP-05), sans conservation permanente (CORP-04). Son usage pour l'équivalence de migration dépend de QO-13 | Cohérent, avec une portée précisée |
| RA-16 (risque à arbitrer) | Traité par CORP-04 pour le corpus. Des données historiques subsistent dans Git (§ 2.2) | Traité, avec une limite signalée |
| RT-03 (référence de migration) | Référence reconstructible garantie. Méthode d'équivalence ouverte | Partiellement traité |
| Préparation de RC-LOT-03 (rapport RC-LOT-02, § 12.6 à § 12.8) | Le § 12.8 prévoyait de documenter « l'emplacement du corpus de référence, conformément à la décision sur QO-30 ». Sous l'option C, le livrable documente plutôt la procédure de reproduction et les preuves (CORP-05). Le § 12.6 (aucun corpus persistant avant QO-30) reste compatible | Cohérent. Lecture actualisée par ce registre |
| `CLAUDE.md` transitoire (§ 5 et § 6 : pas de corpus persistant avant QO-30, analyse hors ligne, tests fictifs en laboratoire) | Compatible : l'option C ne crée aucun corpus persistant. *(r1)* Le § 2 « Autorité documentaire » référence désormais ce registre (OBS-M02-03, § 4) | Cohérent |

**Points d'attention signalés lors de RC-03-M02 et suite donnée en r1 :**

- **Extraits de données réelles dans les rapports.** La frontière entre preuve et copie partielle du corpus réel, que RC-03-M02 avait signalée sans la trancher, est désormais encadrée par l'arbitrage complémentaire OBS-M02-02 (option C, règles CORP-11 à CORP-15, § 3). Le format concret de conservation des preuves et des résultats reste à spécifier (§ 2.3).
- **Référence documentaire dans `CLAUDE.md`.** Ce point est résolu par OBS-M02-03 (option B, § 4) : le § 2 de `CLAUDE.md` référence désormais ce registre. La référence n'est plus manquante.

---

## 3. OBS-M02-02 — Conservation des preuves (complément de QO-30)

- **Référence :** OBS-M02-02
- **Statut :** VALIDÉ — RÉSOLU
- **Option retenue :** C — Conservation de preuves ciblées et reproductibles.
- **Date de validation :** 2026-12-06
- **Autorité de validation :** responsable du projet
- **Contexte (non normatif) :** RC-03-M02 avait signalé une tension non tranchée entre CORP-05, qui impose de conserver preuves, résultats et procédures de reproduction dans les rapports, et CORP-04, qui interdit toute copie permanente supplémentaire du corpus réel. Un extrait de configuration rendue peut en effet contenir des domaines et des adresses réels.
- **Portée :** cet arbitrage complète QO-30 et précise l'articulation entre CORP-04 et CORP-05. Il ne modifie ni la décision QO-30 ni les règles CORP-01 à CORP-10.

### 3.1 Règles normatives validées

- **CORP-11** : Les preuves permanentes sont limitées aux éléments nécessaires à la démonstration et à la reproduction des résultats.
- **CORP-12** : Les artefacts historiques complets sont générés temporairement et ne sont pas intégrés au dépôt.
- **CORP-13** : Les extraits de données réelles ne sont conservés que lorsqu'ils sont nécessaires à la démonstration d'un constat.
- **CORP-14** : Les rapports identifient la référence Git, les commandes, les versions des outils et les résultats nécessaires à la reproduction des contrôles.
- **CORP-15** : Toute omission ou occultation d'une donnée dans une preuve publiée est explicitement signalée, sans modification des données effectivement qualifiées.

### 3.2 Conséquences non normatives

Cette section est une analyse de consolidation. Elle n'ajoute aucune exigence.

- **Éléments de reproduction conservés.** Les rapports conservent les commandes, les références Git, les versions des outils et les résultats nécessaires à la reproduction (CORP-14).
- **Éléments de preuve ciblés.** Ils peuvent conserver des empreintes, des statistiques et des extraits techniques pertinents, dans la limite de ce qu'exige la démonstration (CORP-11, CORP-13).
- **Artefacts historiques complets.** Les configurations Caddy historiques complètes et les copies supplémentaires des déclarations historiques ne sont pas conservées de manière permanente. Elles sont régénérées à la demande depuis `v1-baseline` (CORP-12, CORP-04, CORP-01).
- **Artefacts issus de fixtures fictives.** Des artefacts complets générés à partir de fixtures fictives peuvent être conservés. Leurs modalités seront définies dans le plan de qualification.
- **Données qualifiées et représentation dans les rapports.** Les données effectivement qualifiées restent celles du tag, ni corrigées ni anonymisées (CORP-03). Une omission ou une occultation dans une preuve publiée ne concerne que la représentation dans le rapport, et elle est signalée (CORP-15).

### 3.3 Points restant à spécifier

- Format concret de conservation des preuves et des résultats.
- Modalités de conservation des artefacts issus de fixtures fictives (plan de qualification).

Les autres points non arbitrés du § 2.3 demeurent.

---

## 4. OBS-M02-03 — Référence documentaire dans `CLAUDE.md`

- **Référence :** OBS-M02-03
- **Statut :** VALIDÉ
- **Option retenue :** B — Ajout d'une référence documentaire dans `CLAUDE.md`.
- **Date de validation :** 2026-12-06
- **Autorité de validation :** responsable du projet
- **Nature de la modification autorisée :** ajout exclusif, dans le § 2 « Autorité documentaire » de `CLAUDE.md`, de la référence au présent registre. C'est une actualisation des références documentaires conforme à GOV-11 : aucune disposition existante n'est supprimée ni reformulée, et les règles CORP ne sont pas reproduites dans `CLAUDE.md`.
- **Application effective :** la référence a été ajoutée lors de la mission RC-03-M02-R1, sur la branche `refactor-v2`. Elle reste non commitée, en attente de validation humaine. Texte ajouté :

  ```markdown
  - Arbitrages validés pendant RC-LOT-03 :
    `docs/RC-LOT-03-registre-arbitrages.md`.
  ```

- **Effet sur l'enregistrement historique :** aucun. L'empreinte de `CLAUDE.md` consignée au § 1 (`4ba1b970…`) correspond à l'état du fichier lors de la clôture de RC-03-M01 et reste inchangée. Après application d'OBS-M02-03, le fichier a une empreinte différente.
