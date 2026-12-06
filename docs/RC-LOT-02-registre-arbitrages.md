# RC-LOT-02 — Registre des arbitrages architecturaux de Repository Controller V2

## Métadonnées

| Champ | Valeur |
| --- | --- |
| Lot | RC-LOT-02 — Arbitrages architecturaux et consolidation documentaire |
| Document | Registre consolidé des décisions architecturales V2 |
| Date de rédaction | 2026-12-05 |
| Date de validation des décisions | 2026-12-05 (arbitrages menés avec ChatGPT, validés par le responsable du projet) |
| Rédacteur | Claude (consolidation, sans pouvoir de décision) |
| Dépôt / commit de référence | `repository-controler`, branche `main`, `7106c6628cc07da8bb8a5861e6390960d2d23900` |
| Statut du document | Proposé (r3) — sa validation et la clôture de RC-LOT-02 relèvent exclusivement du responsable du projet |
| Documents associés | `docs/RC-LOT-02-rapport-consolidation.md` (r3) ; `docs/lots/RC-LOT-01-audit.md` (rapport historique, non normatif) |
| Révision r1 | 2026-12-05 — retour de revue du responsable intégré : topologie Lavallée (RC-CAND-013), neutralité des règles V1 non arbitrées (QO-17 à QO-20), orientation de qualification N1/N2/N3, périmètre Gîtes. Aucune décision ni option modifiée |
| Révision r2 | 2026-12-05 — consolidation finale : ajout d'une section distincte pour les **sept arbitrages préparatoires** (PREP-01 à PREP-06, dont PREP-03-BIS) ; corrections rédactionnelles OBS-R1-01 (RC-CAND-004), OBS-R1-02 (RC-CAND-017) et OBS-R1-03 (RC-CAND-011) ; correction d'un dénombrement erroné dans l'analyse de RC-CAND-002 ; renvois analytiques vers les arbitrages préparatoires. Aucune des 21 décisions architecturales, ni aucune option, n'est modifiée |
| Révision r3 | 2026-12-06 — intégration de la revue r2 du responsable : compléments validés de PREP-02 (base de création de `refactor-v2`) et de PREP-06 (remplacement intégral de `CLAUDE.md`, OBS-R2-11), annotation définitive du tag (PREP-01), constat OBS-13, harmonisation de l'analyse de RC-CAND-018 avec la correction OBS-R2-05 du rapport. Les 63 champs normatifs (Statut, Option retenue, Décision) des 21 entrées architecturales sont inchangés (contrôle REV-R2-01 du responsable et comparaison automatisée r2/r3). Les sept arbitrages préparatoires sont conservés |
| Finalisation rédactionnelle de la r3 | 2026-12-06 — après la revue indépendante de la r3 (REV-R3-01 à REV-R3-04) : corrections FIN-01 à FIN-08 (références aux livrables actuels, documents amont, validation d'OBS-12, statut du clone Lavallée). Aucun champ normatif ni complément validé modifié. Pas de révision r4 |

## Règles de lecture

1. Ce registre retranscrit les **21 entrées architecturales** de la mission RC-LOT-02 : **20 décisions validées** et **1 décision devenue sans objet** (RC-CAND-009). Il retranscrit aussi, dans une **section distincte**, les **7 arbitrages préparatoires** validés lors de la revue de la révision r1 (gouvernance, Git, sources de données, documentation). Ces derniers complètent les décisions architecturales sans en modifier aucune.
2. Seul le contenu des champs **Statut**, **Option retenue** et **Décision** a valeur d'exigence. Les autres champs (conséquences, composants, dépendances) sont une analyse de consolidation. Ils n'ajoutent aucune exigence.
3. Les exemples YAML repris de la mission sont **illustratifs**. Leur syntaxe n'est pas validée : la syntaxe définitive relève de RC-LOT-04.
4. Quand la mission ne donne pas de justification explicite, le champ **Justification** reformule les objectifs généraux de la mission (§ 1 : simplicité proportionnée, administration par une seule personne, configuration rarement modifiée, mutualisation entre infrastructures). Ces reformulations sont signalées par la mention « (reformulation) ».
5. Le champ **Points restant à spécifier** ne liste que des questions. Il ne propose aucune réponse. Les identifiants `QO-xx` renvoient à la section 10 du rapport de consolidation.
6. Une règle V1 **non couverte** par un arbitrage (QO-17 à QO-20) n'est ni supprimée ni reconduite automatiquement. Elle reste ouverte jusqu'à son traitement en RC-LOT-04, selon le principe directeur de la V2 : une complexité proportionnée aux besoins opérationnels réels.
7. Les décisions de ce registre **remplacent**, pour la V2, les décisions contraires de `docs/04E-…-v0_3.md` et `docs/06B-…-v0_2.md`. Ces deux documents restent la référence de la V1 jusqu'à leur archivage (voir le rapport, § 6 et § 7). Elles ne modifient pas rétroactivement ces spécifications historiques : le périmètre historique V1 et le périmètre cible V2 sont distingués.
8. Les arbitrages préparatoires portent des identifiants `PREP-xx`. Leurs règles portent des préfixes propres : `GIT-` (Git), `SOT-` (sources de vérité), `EXT-` (externalisation), `DOC-` (documentation), `INV-` (inventaire RC-LOT-08) et `GOV-` (gouvernance). Leurs champs **Statut**, **Option retenue** et **Décision** ont la même valeur d'exigence que ceux des décisions architecturales. Les arborescences, noms de variables, formats et interfaces qu'ils renvoient à RC-LOT-04 ne sont pas décidés.
9. Le rapport historique RC-LOT-01 (`docs/lots/RC-LOT-01-audit.md`) est **non normatif** (GOV-09). Les lettres d'option de ce registre désignent les options présentées lors des séances d'arbitrage. Elles ne correspondent pas nécessairement aux options (a) à (d) de RC-LOT-01.
10. *(r3)* Les **compléments validés** apportés par le responsable lors de la revue r2 figurent dans un champ distinct, intitulé « Complément validé (r3) », sous l'arbitrage préparatoire qu'ils complètent (PREP-02 et PREP-06). Ils ont la même valeur d'exigence que le champ « Décision » qu'ils complètent, sans le réécrire.

## Tableau de synthèse

| # | Identifiant | Intitulé | Statut | Option |
| --- | --- | --- | --- | --- |
| 1 | RP-01 | Nouveau modèle déclaratif unique | VALIDÉ | C |
| 2 | RP-10 | Inventaire central des backends | VALIDÉ | C |
| 3 | RC-CAND-001 | Architecture du moteur de normalisation | VALIDÉ | C |
| 4 | RC-CAND-002 | Nouveau modèle déclaratif | VALIDÉ | A |
| 5 | RC-CAND-003 | Contrat de l'inventaire des backends | VALIDÉ | A |
| 6 | RC-CAND-004 | Convergence globale uniquement | VALIDÉ | C |
| 7 | RC-CAND-005 | Protection contre les erreurs de cible | VALIDÉ | C |
| 8 | RC-CAND-006 | Suppression de `frontend_protocol` | VALIDÉ | B |
| 9 | RC-CAND-007 | Unification de la validation | VALIDÉ | B |
| 10 | RC-CAND-008 | Actualisation des règles documentaires | VALIDÉ | D |
| 11 | RC-CAND-009 | Conservation du nommage des fragments | **SANS OBJET** | — |
| 12 | RC-CAND-010 | Validation et rollback automatique | VALIDÉ | B |
| 13 | RC-CAND-011 | Suppression de la CA interne | VALIDÉ | (option non nommée) |
| 14 | RC-CAND-012 | Plusieurs backends par route | VALIDÉ | C |
| 15 | RC-CAND-013 | Suppression de la notion d'environnement | VALIDÉ | (option non nommée) |
| 16 | RC-CAND-014 | Moteur générique mutualisé | VALIDÉ | B |
| 17 | RC-CAND-015 | Qualification du rôle | VALIDÉ | B |
| 18 | RC-CAND-016 | Suppression de la détection des fragments obsolètes | VALIDÉ | (option non nommée) |
| 19 | RC-CAND-017 | Reconstruction intégrale de la configuration | VALIDÉ | (option non nommée) |
| 20 | RC-CAND-018 | Propriété exclusive de la configuration générée | VALIDÉ | (option non nommée) |
| 21 | RC-CAND-019 | Caddyfile unique | VALIDÉ | (option non nommée) |

Total des décisions architecturales : **20 VALIDÉ**, **1 SANS OBJET**.

Arbitrages préparatoires (section distincte, après RC-CAND-019) :

| # | Identifiant | Intitulé | Statut | Option |
| --- | --- | --- | --- | --- |
| P1 | PREP-01 | Tag de référence V1 (`v1-baseline`) | VALIDÉ | C |
| P2 | PREP-02 | Stratégie de branches Git (`refactor-v2`) | VALIDÉ | B |
| P3 | PREP-03 | Source de vérité des adresses | VALIDÉ | C |
| P4 | PREP-03-BIS | Externalisation des inventaires | VALIDÉ | C |
| P5 | PREP-04 | Versionnement du rapport d'audit RC-LOT-01 | VALIDÉ | C |
| P6 | PREP-05 | Inventaire opérationnel des proxies Lavallée (report en RC-LOT-08) | VALIDÉ | B |
| P7 | PREP-06 | Réécriture progressive de `CLAUDE.md` | VALIDÉ | C |

Total des arbitrages préparatoires : **7 VALIDÉ**.

---

## RP-01 — Nouveau modèle déclaratif unique

- **Statut :** VALIDÉ
- **Option retenue :** C
- **Date de validation :** 2026-12-05
- **Contexte :** La V1 utilise un modèle de registre à trois niveaux : fiche `project_name`, puis `published_services[]` (`service_id`, `listen_port`, `frontend_protocol`), puis `routes[]` (`route_id`, `handler`, `backends[]` ou `redirect`). Il est défini par 04E § 6 et `schemas/registry-entry.schema.json`. Il est utilisé par 16 fiches (9 staging, 7 production).
- **Décision :** Adopter un nouveau modèle déclaratif unique pour Repository Controller V2. Ne pas maintenir durablement deux syntaxes déclaratives. La migration des déclarations historiques fera l'objet d'une opération contrôlée.
- **Justification :** (reformulation) Un modèle unique évite de maintenir deux syntaxes, deux validations et deux chemins de génération. La migration reste contrôlée et ponctuelle.
- **Conséquences fonctionnelles :** Les déclarations V1 ne seront pas lues par le moteur V2. Avant de passer en V2, une infrastructure existante (Lavallée) doit convertir ses déclarations. Aucune période de double syntaxe n'est prévue de manière durable.
- **Conséquences techniques :** Le schéma V1 et la logique de validation V1 sont remplacés, pas étendus. Il faut définir un procédé de migration des 16 fiches existantes : outil ou conversion manuelle, à décider (QO-13).
- **Composants du dépôt concernés :** `schemas/registry-entry.schema.json`, `schemas/validate_registry.py`, `roles/reverse_proxy/tasks/registry_load.yml`, `registry/**`, `README.md` (§ « Modèle du registre »).
- **Dépendances avec les autres décisions :** Précisée par RC-CAND-002 (forme du modèle) et RC-CAND-003 (inventaire des backends). Rendue possible par RP-10. Conditionne RC-CAND-001 et RC-CAND-007.
- **Points restant à spécifier :** Procédure de migration contrôlée (outil ou manuelle, vérification d'équivalence du Caddyfile produit). Sens exact de « durablement » : une coexistence transitoire pendant RC-LOT-08 est-elle admise ? (QO-13).

---

## RP-10 — Inventaire central des backends

- **Statut :** VALIDÉ
- **Option retenue :** C
- **Date de validation :** 2026-12-05
- **Contexte :** En V1, chaque route porte ses backends en ligne (`host`, `target_port`) dans la fiche du registre. Un même backend est donc répété (exemple : `192.168.1.17` trois fois dans `registry/production/facturier.yml`). 04E interdit de résoudre `host` via l'inventaire Ansible.
- **Décision :** Séparer les déclarations des services publiés de l'inventaire des backends. L'inventaire des backends doit être indépendant de l'inventaire Ansible. Cette séparation doit notamment permettre l'introduction ultérieure du DNS interne.
- **Justification :** Permettre de remplacer les adresses IPv4 des backends par des noms DNS sans modifier les déclarations des services publiés (mission § 3.4). (reformulation) Une adresse de backend modifiée ne se corrige qu'à un seul endroit.
- **Conséquences fonctionnelles :** L'opérateur administre deux types de déclarations : les services publiés et les backends. Changer l'adresse d'un backend ne touche pas aux services publiés.
- **Conséquences techniques :** Le moteur doit résoudre les références des services vers les backends (RC-CAND-001) et contrôler leur intégrité (RC-CAND-007). L'inventaire Ansible ne sert pas de source pour les backends.
- **Composants du dépôt concernés :** `registry/**` (champ `backends[]` en ligne), `schemas/*`, `tasks/registry_load.yml`, `templates/fragment.caddy.j2`. Nouveau composant : inventaire des backends (à créer).
- **Dépendances avec les autres décisions :** Précisée par RC-CAND-003. Nécessaire à RC-CAND-002 (déclaration minimale `backend: <nom>`). Exploitée par RC-CAND-001 et RC-CAND-007. Compatible avec RC-CAND-012 (une route, un backend).
- **Points restant à spécifier :** Emplacement physique et format de l'inventaire des backends. Un fichier ou plusieurs ? Espace de noms des identifiants. Comportement face à un backend déclaré mais non référencé (QO-02). *Précision r2 :* PREP-03-BIS place cet inventaire dans les dépôts d'infrastructure et le distingue de l'inventaire Ansible et du registre des services publiés. L'arborescence et le format restent à définir en RC-LOT-04.

---

## RC-CAND-001 — Architecture du moteur de normalisation

- **Statut :** VALIDÉ
- **Option retenue :** C
- **Date de validation :** 2026-12-05
- **Contexte :** En V1, il n'y a pas de modèle interne distinct. La validation est faite par une série d'`ansible.builtin.assert` (`tasks/registry_load.yml`). Le rendu est fait directement depuis les fiches brutes (`templates/fragment.caddy.j2`). L'orchestration repose sur `set_fact`.
- **Décision :** Abandonner le modèle interne historique et introduire un nouveau modèle interne minimal. La normalisation sera réalisée en Python. La représentation intermédiaire sera générée en mémoire, sans état persistant supplémentaire. Répartition des responsabilités :
  - YAML : déclarations administratives.
  - Python : validation, résolution des références et normalisation.
  - Jinja2 : génération du Caddyfile.
  - Ansible : installation et convergence.
  - Caddy : validation technique et exécution.
- **Justification :** (reformulation) Une logique sémantique écrite en Jinja/`assert` est difficile à tester et à faire évoluer. Python permet des contrôles et des tests unitaires plus lisibles, avec une séparation nette des responsabilités.
- **Conséquences fonctionnelles :** Aucune pour l'opérateur, en dehors de messages d'erreur produits par un composant unique.
- **Conséquences techniques :** Il faut créer un composant Python, et choisir son point d'intégration avec Ansible : filtre, module, lookup ou script (QO-03). Le template Jinja2 reçoit une représentation déjà normalisée. La représentation intermédiaire n'est jamais écrite sur disque de manière persistante.
- **Composants du dépôt concernés :** `tasks/registry_load.yml` (à remplacer), `tasks/main.yml`, `templates/*.j2`, `schemas/validate_registry.py`. Nouveau composant Python (à créer).
- **Dépendances avec les autres décisions :** Consomme RP-01, RC-CAND-002 et RC-CAND-003. Porte RC-CAND-007. Alimente RC-CAND-019 (template unique). Doit rester compatible avec RC-CAND-017 (reconstruction intégrale) et avec le principe de non-persistance.
- **Points restant à spécifier :** Forme de la représentation normalisée. Point d'intégration Python ↔ Ansible et lieu d'exécution (contrôleur). Dépendances Python et leur versionnement (QO-03, QO-15).

---

## RC-CAND-002 — Nouveau modèle déclaratif

- **Statut :** VALIDÉ
- **Option retenue :** A
- **Date de validation :** 2026-12-05
- **Contexte :** Une fiche V1 d'un service simple compte environ 15 lignes utiles (`project_name`, `domain`, `published_services`, `service_id`, `listen_port`, `frontend_protocol`, `routes`, `route_id`, `path`, `handler`, `backends`, `backend_id`, `host`, `target_port`).
- **Décision :** Adopter une déclaration minimale avec des extensions pour les services complexes. Un service simple doit pouvoir être déclaré avec seulement deux paramètres. Exemple **illustratif** :

  ```yaml
  domain: auth.ranrupt.lavallee.tech
  backend: keycloak
  ```

  Les routes multiples, les redirections, les ports HTTPS spécifiques et les suppressions de préfixes doivent pouvoir être déclarés lorsque c'est nécessaire. La syntaxe définitive de ces extensions sera spécifiée dans RC-LOT-04.
- **Justification :** Proportionner la complexité aux besoins réels : la majorité des services publiés sont simples. Dans le registre actuel, 12 services publiés sur 20 (8 fiches sur 16) se réduisent à une route `/` sur le port 443 vers un seul backend. *(Dénombrement corrigé en r2 : la r1 indiquait à tort « 13 fiches sur 16 ».)*
- **Conséquences fonctionnelles :** Un service simple se déclare en deux paramètres. Quatre cas avancés doivent rester exprimables : routes multiples (facturier), redirections (nextcloud DAV), port HTTPS spécifique (fédération Matrix 8448), suppression de préfixe (facturier `/app/*`).
- **Conséquences techniques :** La normalisation (RC-CAND-001) doit appliquer des valeurs par défaut : route `/`, port 443, protocole HTTPS. Les identifiants V1 qui ne servaient qu'au ciblage ou au nommage des fragments (`service_id`, `route_id`, `backend_id`, `project_name`) perdent leur raison d'être (voir RC-CAND-004 et RC-CAND-019). Leur maintien ou leur retrait relève de RC-LOT-04.
- **Composants du dépôt concernés :** `schemas/registry-entry.schema.json`, `registry/**`, `templates/fragment.caddy.j2` (logique `handle` / `handle_path` / `redir`), `README.md`.
- **Dépendances avec les autres décisions :** Repose sur RP-01 et RP-10. Contraint par RC-CAND-006 (HTTPS seul, ports HTTPS spécifiques) et RC-CAND-012 (un backend par route). Normalisé par RC-CAND-001.
- **Points restant à spécifier :** Syntaxe des extensions. Unité de fichier : un domaine par fichier ou plusieurs ? Représentation de la route par défaut. Priorité des routes et des redirections. Plusieurs ports pour un même domaine (QO-01, QO-04, QO-05, QO-06).

---

## RC-CAND-003 — Contrat de l'inventaire des backends

- **Statut :** VALIDÉ
- **Option retenue :** A
- **Date de validation :** 2026-12-05
- **Contexte :** En V1, `backends[]` est porté par chaque route, avec `backend_id`, `host` et `target_port`. Le transport est implicitement HTTP.
- **Décision :** Un backend représente un point d'accès applicatif identifié par un nom unique, un hôte et un port. Exemple **illustratif** :

  ```yaml
  backends:
    keycloak:
      host: 192.168.1.41
      port: 8080
  ```

  Le modèle doit permettre de remplacer l'adresse IPv4 par un nom DNS. Les noms DNS doivent être conservés dans la configuration Caddy générée. Ils ne doivent pas être remplacés par des adresses IP résolues pendant la normalisation. Les modalités détaillées de validation de cet inventaire seront formalisées dans RC-LOT-04.
- **Justification :** Préparer le DNS interne futur (mission § 3.4) sans changer le contrat. Une résolution DNS doit avoir lieu au moment de l'exécution par Caddy, et non être figée au moment de la génération.
- **Conséquences fonctionnelles :** Un backend se déclare par `nom → (hôte, port)`. Passer d'une adresse IPv4 à un nom DNS ne modifie qu'une seule valeur de l'inventaire des backends.
- **Conséquences techniques :** La normalisation ne doit faire **aucune** résolution DNS. Le champ hôte accepte une IPv4 ou un nom DNS. Les règles exactes de validation sont reportées (IPv6 ? noms courts ?). Aucun champ de protocole n'est attendu (RC-CAND-006 : transport HTTP).
- **Composants du dépôt concernés :** `schemas/registry-entry.schema.json` (`$defs.backend`), `registry/**`. Nouveau composant : inventaire des backends.
- **Dépendances avec les autres décisions :** Précise RP-10. Compatible avec RC-CAND-012. Contraint par RC-CAND-006 (transport HTTP). Validé par RC-CAND-007.
- **Points restant à spécifier :** Règles de validation de `host` et de `port`. Unicité des noms. Traitement des backends non référencés. Format de fichier (QO-02).

---

## RC-CAND-004 — Convergence globale uniquement

- **Statut :** VALIDÉ
- **Option retenue :** C
- **Date de validation :** 2026-12-05
- **Contexte :** La V1 expose deux playbooks : `converge-proxy.yml` (convergence complète) et `converge-route.yml` (convergence ciblée, adressée par `environment` + `domain` + `service_id` + `route_id`, avec cinq cas PRESENT / ABSENT ×2 / NOOP / incohérence). Cela représente 172 lignes dans `tasks/converge_route.yml`, plus la logique de résolution `domain → project_name` dans `registry_load.yml`.
- **Décision :** Supprimer la convergence ciblée. Supprimer notamment :
  - le playbook `converge-route.yml` ;
  - les mécanismes de sélection individuelle des routes et des services ;
  - les branches de traitement propres à la convergence partielle ;
  - les identifiants qui ne servent qu'au ciblage.

  Toute convergence reconstruit intégralement la configuration déclarée.
- **Justification :** (reformulation) Avec une configuration rarement modifiée et un administrateur unique, la convergence ciblée apporte peu par rapport à sa complexité (cinq cas, résolution de domaine, contournement du mot réservé `environment`, tests dédiés).
- **Conséquences fonctionnelles :** Une seule opération de convergence. On ne peut plus appliquer une modification isolée en laissant d'autres modifications déclarées en attente. Toute convergence applique l'ensemble des déclarations valides fournies au moteur. Les éventuelles conditions relatives à leur versionnement Git seront définies en RC-LOT-04. *(Formulation corrigée en r2, OBS-R1-01 ; QO-17 reste ouverte.)*
- **Conséquences techniques :** Suppression de `converge_route.yml`, de la résolution `domain → project_name`, de l'assertion sur les quatre paramètres et de leurs tests. La convergence devient un flux linéaire unique.
- **Composants du dépôt concernés :** `playbooks/converge-route.yml`, `roles/reverse_proxy/tasks/converge_route.yml`, `tasks/registry_load.yml` (bloc de résolution de domaine), `tasks/candidate_build.yml` (logique de recopie partielle), `tests/run_tests.sh` (sections `converge-route.yml`), `.github/workflows/ci.yml` (`--syntax-check` de `converge-route.yml`), `README.md`, `CLAUDE.md` (règle 2).
- **Dépendances avec les autres décisions :** Forme un tout cohérent avec RC-CAND-017 (reconstruction intégrale), RC-CAND-019 (Caddyfile unique) et RC-CAND-016 (plus de détection des fragments obsolètes). Simplifie RC-CAND-010.
- **Points restant à spécifier :** Nom et nombre des points d'entrée publics de la V2 : un seul playbook ? une installation séparée ? une initialisation de l'identité séparée ? (QO-23, QO-07).

---

## RC-CAND-005 — Protection contre les erreurs de cible

- **Statut :** VALIDÉ
- **Option retenue :** C
- **Date de validation :** 2026-12-05
- **Contexte :** En V1, la seule protection contre une erreur de cible est la correspondance `-e environment=` ↔ `environment_name` de l'inventaire, en convergence ciblée uniquement. La règle « ne jamais exécuter contre la production sans validation » est une discipline humaine qui n'est pas mise en œuvre techniquement (README). Le passage à un moteur mutualisé (RC-CAND-014) et la suppression des environnements (RC-CAND-013) ôtent cette protection.
- **Décision :** Mettre en place une vérification croisée entre :
  1. l'identité déclarée dans l'inventaire Ansible ;
  2. l'identité déclarée dans la configuration de publication ;
  3. l'identité persistante enregistrée sur le reverse proxy cible.

  Toute absence ou incohérence d'identité doit interrompre la convergence avant modification du serveur. L'identité persistante ne doit jamais être corrigée automatiquement par une convergence ordinaire. Les noms de variables, l'emplacement du fichier d'identité et la procédure d'initialisation restent à spécifier.
- **Justification :** (reformulation) Avec plusieurs infrastructures (Ranrupt, Lavallée) et un moteur commun, une erreur d'inventaire pourrait appliquer la configuration d'une infrastructure à un autre proxy. Comme la configuration est reconstruite intégralement (RC-CAND-017), une telle erreur remplacerait toute la configuration de la cible.
- **Conséquences fonctionnelles :** Une convergence échoue tant que les trois identités ne concordent pas. Une procédure explicite, distincte d'une convergence ordinaire, est nécessaire pour initialiser l'identité d'un nouveau proxy.
- **Conséquences techniques :** Un fichier d'identité persistant est déposé sur le proxy. Le moteur doit le lire et le comparer avant toute écriture. Ce fichier n'est ni un index ni un état dérivable : la règle V1 « aucun fichier d'état hors fragments » (CLAUDE.md règle 3) doit être réécrite pour en tenir compte.
- **Composants du dépôt concernés :** `inventories/*/group_vars/proxy.yml` (`environment_name`, à remplacer), `roles/reverse_proxy/defaults/main.yml`, `tasks/preflight.yml` ou un nouveau composant de vérification, `CLAUDE.md` (règles 3 et 9).
- **Dépendances avec les autres décisions :** Compense RC-CAND-013 et RC-CAND-014. Première étape de RC-CAND-010. Interagit avec le premier déploiement (RC-CAND-010, point non spécifié).
- **Points restant à spécifier :** Noms des variables. Format de l'identité. Emplacement et droits du fichier. Procédure d'initialisation, y compris pour un proxy déjà en service (cas de Lavallée, selon la topologie retenue en RC-LOT-08). Comportement au premier déploiement (QO-07, QO-10).

---

## RC-CAND-006 — Suppression de `frontend_protocol`

- **Statut :** VALIDÉ
- **Option retenue :** B
- **Date de validation :** 2026-12-05
- **Contexte :** En V1, `frontend_protocol` (`http` | `https`) est obligatoire pour chaque service publié et fait partie de la clé d'unicité `(frontend_protocol, listen_port)`. Les 16 fiches actuelles utilisent toutes `https`.
- **Décision :** Supprimer le paramètre `frontend_protocol`. HTTPS devient systématiquement le protocole frontal des services publiés. Conserver :
  - HTTPS automatique ;
  - la gestion des certificats ACME ;
  - la redirection HTTP vers HTTPS ;
  - la possibilité de publier des services sur des ports HTTPS spécifiques.

  La publication exclusivement HTTP est hors périmètre. La communication entre Caddy et les backends reste en HTTP dans le périmètre actuel.
- **Justification :** (reformulation) Aucun service actuel n'utilise la publication en HTTP. Le paramètre ajoute une dimension de validation inutile.
- **Conséquences fonctionnelles :** On ne peut plus publier un service en HTTP simple. Les ports HTTPS spécifiques restent possibles, comme 8448 pour la fédération Matrix.
- **Conséquences techniques :** Retrait de `frontend_protocol` du schéma, des assertions et de l'en-tête de fragment. La clé d'unicité devient `(domaine, port)` ou équivalent (RC-LOT-04). Le transport vers les backends reste HTTP (règle V1 maintenue).
- **Composants du dépôt concernés :** `schemas/registry-entry.schema.json`, `tasks/registry_load.yml`, `templates/fragment.caddy.j2`, `registry/**` (16 fiches), `README.md`.
- **Dépendances avec les autres décisions :** Contraint RC-CAND-002 (ports HTTPS spécifiques). Lié à RC-CAND-011 : le HTTPS reste assuré par ACME public, sans CA interne. Lié à RC-CAND-015 (qualification sans CA interne).
- **Points restant à spécifier :** Comportement de la redirection HTTP→HTTPS pour un service publié sur un port non standard. Ports nécessaires aux challenges ACME (QO-04, QO-12).

---

## RC-CAND-007 — Unification de la validation

- **Statut :** VALIDÉ
- **Option retenue :** B
- **Date de validation :** 2026-12-05
- **Contexte :** En V1, la validation est répartie entre `yamllint`, JSON Schema en CI (`schemas/validate_registry.py`) et `ansible.builtin.assert` à l'exécution (`registry_load.yml`, environ 15 assertions). Plusieurs règles sont dupliquées : format des identifiants, champs obligatoires, exclusivité `backends` / `redirect`.
- **Décision :** Centraliser la validation déclarative dans un composant Python unique, utilisé pendant le développement, dans la CI et lors des déploiements. Conserver JSON Schema pour la validation structurelle. Utiliser Python pour les contrôles sémantiques, l'intégrité des références, la détection des incohérences et la normalisation. Ne pas dupliquer ces règles dans les tâches Ansible. Les contrôles opérationnels restent de la responsabilité d'Ansible. La validation technique du Caddyfile reste de la responsabilité de Caddy.
- **Justification :** (reformulation) Supprimer la duplication des règles et les écarts possibles entre la CI et le déploiement.
- **Conséquences fonctionnelles :** Les mêmes erreurs sont signalées avec les mêmes messages en local, en CI et au déploiement.
- **Conséquences techniques :** Le composant Python est le seul endroit où vivent les règles déclaratives. Les tâches Ansible ne contiennent plus d'`assert` déclaratifs, seulement des contrôles opérationnels : identité de la cible, et d'éventuels autres contrôles dont le sort n'est pas arbitré (OS : QO-19, propreté Git : QO-17). Le composant doit pouvoir s'exécuter dans la CI du moteur **et** dans celle des dépôts d'infrastructure (RC-CAND-014).
- **Composants du dépôt concernés :** `schemas/registry-entry.schema.json`, `schemas/validate_registry.py`, `tasks/registry_load.yml`, `.github/workflows/ci.yml`, `.yamllint.yml`.
- **Dépendances avec les autres décisions :** Implémente une partie de RC-CAND-001. Dépend de RP-01, RC-CAND-002 et RC-CAND-003. Étape de RC-CAND-010 (« validation des déclarations »). Distribution liée à RC-CAND-014.
- **Points restant à spécifier :** Interface du composant (CLI et bibliothèque). Mode d'appel depuis Ansible. Dépendances (`jsonschema`, `PyYAML`) et leur disponibilité sur le contrôleur. Rôle résiduel de `yamllint` (QO-03, QO-15, QO-29).

---

## RC-CAND-008 — Actualisation des règles documentaires

- **Statut :** VALIDÉ
- **Option retenue :** D
- **Date de validation :** 2026-12-05
- **Contexte :** La documentation normative actuelle est constituée de 04E v0.3, 06B v0.2, MIGRATION-NOTES et CLAUDE.md. Elle décrit exclusivement la V1. CLAUDE.md la déclare « autorité absolue ».
- **Décision :** Archiver le code et les spécifications historiques dans Git. Créer, avant la refactorisation, un tag de référence identifiant la V1. Reconstruire une documentation normative consacrée exclusivement à la V2. La documentation historique devenue obsolète devra être supprimée de la branche V2 après vérification de son archivage. La documentation encore pertinente pourra être réutilisée et actualisée. Prévoir notamment :
  - un registre des arbitrages ;
  - des spécifications fonctionnelles V2 ;
  - des spécifications techniques V2 ;
  - un plan d'implémentation V2 ;
  - une réécriture de `CLAUDE.md`.

  La création effective du tag et la suppression des documents historiques ne sont pas autorisées dans la mission RC-LOT-02.
- **Justification :** (reformulation) Une seule documentation normative en vigueur, sans perte de l'historique, qui reste accessible par Git.
- **Conséquences fonctionnelles :** Les agents et l'opérateur ne disposent plus que d'une seule référence V2 sur la branche V2. La V1 reste consultable par son tag.
- **Conséquences techniques :** Il faut créer un tag annoté avant la première modification V2. Les documents historiques sont supprimés de la branche V2 uniquement après vérification de leur présence dans le tag. CLAUDE.md doit être réécrit.
- **Composants du dépôt concernés :** `docs/04E-…-v0_3.md`, `docs/06B-…-v0_2.md`, `docs/MIGRATION-NOTES.md`, `README.md`, `CLAUDE.md`, les huit `README.md` de sous-répertoires.
- **Dépendances avec les autres décisions :** Transverse. Ce registre en est le premier livrable. Conditionne RC-LOT-04 : les règles actuelles de CLAUDE.md font de 04E la seule source de vérité.
- **Points restant à spécifier :** Sort de MIGRATION-NOTES : ses informations propres à Lavallée doivent être transférées vers le dépôt d'infrastructure (voir le rapport, § 6 à § 9). Ce document ne constitue pas une source d'adresses opérationnelles (SOT-03). *Points tranchés en r2 par des arbitrages préparatoires :* nom du tag (`v1-baseline`, PREP-01), stratégie de branches (PREP-02), versionnement du rapport RC-LOT-01 (PREP-04), calendrier de réécriture de `CLAUDE.md` (PREP-06).

---

## RC-CAND-009 — Conservation du nommage des fragments

- **Statut :** **SANS OBJET**
- **Option retenue :** Aucune
- **Date de validation :** 2026-12-05 (constat de caducité)
- **Contexte :** En V1, chaque fragment est nommé `<project_name>__<service_id>.caddy`. Le séparateur `__` impose l'interdiction de `_` dans les identifiants (CLAUDE.md règle 6) et porte un en-tête auto-descriptif `managed-by`.
- **Décision :** Cet arbitrage est sans objet, parce que les fragments multiples sont abandonnés au profit d'un Caddyfile unique (RC-CAND-019).
- **Justification :** Il n'y a plus de fragments à nommer.
- **Conséquences fonctionnelles :** Aucune.
- **Conséquences techniques :** La contrainte « `_` interdit » n'a plus de justification technique V1. Son éventuel maintien comme règle de format relève de RC-LOT-04, sans que cela rouvre cet arbitrage.
- **Composants du dépôt concernés :** `tasks/fragment_render.yml`, `templates/fragment.caddy.j2`, `CLAUDE.md` (règles 4 et 6).
- **Dépendances avec les autres décisions :** Découle de RC-CAND-019.
- **Points restant à spécifier :** Aucun pour cet arbitrage.

---

## RC-CAND-010 — Validation et rollback automatique

- **Statut :** VALIDÉ
- **Option retenue :** B
- **Date de validation :** 2026-12-05
- **Contexte :** La V1 construit un espace candidat (copie de `conf.d/` plus des fragments régénérés), le valide avec `caddy validate`, le compare avec `diff -rq` en ignorant les lignes d'horodatage, puis bascule par renommage de répertoire (`conf.d` → `conf.d.previous`) et recharge Caddy par handler. 04E § 9.6 accepte explicitement qu'un échec du reload après la bascule ne soit **pas** annulé : l'opérateur relance.
- **Décision :** Conserver un mécanisme de convergence simple comprenant :
  - vérification de l'identité de la cible ;
  - validation des déclarations ;
  - génération déterministe du Caddyfile candidat ;
  - validation du candidat avec `caddy validate` ;
  - comparaison avec le Caddyfile actif ;
  - idempotence ;
  - reload conditionnel ;
  - sauvegarde de la configuration précédente ;
  - rollback automatique en cas d'échec du reload.

  Ne pas introduire de moteur transactionnel spécifique complexe, de verrouillage des convergences concurrentes, de système de journalisation transactionnelle dédié, ni de vérifications opérationnelles approfondies des applications publiées. Les erreurs de convergence et de rollback doivent néanmoins être explicitement signalées par Ansible. L'absence de verrouillage implique de ne pas lancer simultanément plusieurs convergences sur le même reverse proxy. L'utilisation de `block` et `rescue` est une **piste d'implémentation**, et non une exigence technique définitivement validée. Le premier déploiement, la restauration du fichier précédent et les cas d'échec du rollback restent à spécifier.
- **Justification :** (reformulation) Conserver les garanties opérationnelles essentielles (jamais de configuration invalide activée, idempotence, retour arrière) sans mécanique transactionnelle disproportionnée pour un administrateur unique.
- **Conséquences fonctionnelles :** Une convergence sans changement ne modifie rien et ne recharge pas Caddy. Un échec du reload restaure la configuration précédente et est signalé. L'opérateur ne doit jamais lancer deux convergences en parallèle sur un même proxy.
- **Conséquences techniques :** La bascule de répertoires `conf.d` / `conf.d.previous` disparaît au profit de la sauvegarde d'un fichier unique. Le reload doit être exécuté de façon à ce que son résultat déclenche le rollback. En V1, le reload est un handler différé en fin de play, ce qui ne le permet pas (QO-11). La comparaison suppose une génération strictement déterministe, sans horodatage dans le contenu comparé (QO-09).
- **Composants du dépôt concernés :** `tasks/candidate_build.yml`, `tasks/candidate_validate.yml`, `tasks/candidate_apply.yml`, `handlers/main.yml`, `tasks/deployment_log.yml` (à étudier au regard de « pas de journalisation transactionnelle dédiée »), `tests/run_tests.sh`.
- **Dépendances avec les autres décisions :** Intègre RC-CAND-005 et RC-CAND-007. Repose sur RC-CAND-017, RC-CAND-018 et RC-CAND-019. À qualifier par RC-CAND-015.
- **Points restant à spécifier :** Premier déploiement sans configuration précédente. Modalités de restauration. Faut-il recharger après la restauration ? Cas d'échec du rollback. Emplacement et rétention de la sauvegarde. Mécanisme d'exécution (`block`/`rescue` ou autre). Statut du journal de déploiement V1 (QO-10, QO-11, QO-20).

---

## RC-CAND-011 — Suppression de la CA interne

- **Statut :** VALIDÉ
- **Option retenue :** Option non nommée dans la mission (décision unique)
- **Date de validation :** 2026-12-05
- **Contexte :** En staging V1, `caddy_tls_mode: internal` produit `local_certs` dans le Caddyfile principal. Un endpoint HTTP `http://ca.lavallee.local/root.crt` distribue le certificat racine de la CA interne Caddy. Des tests dédiés démarrent cet endpoint (`tests/run_tests.sh`).
- **Décision :** Supprimer la gestion de la CA interne de Repository Controller. Cela concerne notamment `local_certs`, `tls internal`, `caddy_tls_mode`, `staging_ca_endpoint_domain`, l'endpoint de distribution de `root.crt`, ainsi que les mécanismes et tests associés exclusivement à cette CA. Conserver la gestion automatique des certificats publics par Caddy. Une éventuelle PKI interne destinée à Proxmox ou à d'autres services fera l'objet d'un projet indépendant.
- **Justification :** (reformulation) Les futures applications de staging seront publiées sur des sous-domaines publics (mission § 3.3). La CA interne et sa distribution sortent du périmètre du reverse proxy.
- **Conséquences fonctionnelles :** Il n'y a plus d'endpoint `root.crt`. Les services publiés utilisent le mécanisme de gestion automatique des certificats publics de Caddy. L'obtention effective des certificats sera vérifiée lors de la qualification N3. *(Formulation corrigée en r2, OBS-R1-03 ; aucune CA interne n'est réintroduite.)* Les domaines non publics (exemple : `*.lavallee.local` en staging Lavallée) ne sont plus couverts par un mécanisme du rôle (voir QO-26).
- **Conséquences techniques :** Retrait des branches conditionnelles `caddy_tls_mode`, du bloc d'endpoint dans `Caddyfile.j2`, de l'assertion `caddy_tls_mode` dans `install.yml` et des tests associés. Le contact ACME (`caddy_acme_email`) reste un besoin, dont l'emplacement doit être précisé (QO-21).
- **Composants du dépôt concernés :** `templates/Caddyfile.j2`, `tasks/install.yml`, `tasks/candidate_validate.yml` (assertion `caddy_tls_mode`), `defaults/main.yml` (commentaires), `inventories/staging/group_vars/proxy.yml`, `inventories/production/group_vars/proxy.yml`, `tests/run_tests.sh`, `README.md` (§ « Endpoint root.crt », checklist point 5).
- **Dépendances avec les autres décisions :** Cohérent avec RC-CAND-006 et RC-CAND-013. A une incidence sur RC-CAND-015 (qualification locale sans CA interne) et sur la migration de Lavallée (RC-LOT-08).
- **Précision apportée lors de la revue (responsable du projet, 2026-12-05) :** la suppression reste validée. Aucun mécanisme de CA interne ne doit être réintroduit dans Repository Controller pour répondre aux seuls besoins de qualification. Cette précision délimite la décision existante et n'en crée pas de nouvelle.
- **Points restant à spécifier :** Modalités de qualification TLS sur les VM temporaires du Tuxedo (voir l'orientation N1/N2/N3 sous RC-CAND-015). Traitement des domaines staging Lavallée non publics lors de la migration (QO-12, QO-26).

---

## RC-CAND-012 — Plusieurs backends par route

- **Statut :** VALIDÉ
- **Option retenue :** C
- **Date de validation :** 2026-12-05
- **Contexte :** La V1 accepte `backends[]` avec `minItems: 1` (répartition de charge possible, illustrée par 04E § 6.12.5). Constat sur le dépôt : les 24 routes `reverse_proxy` des 16 fiches ont toutes **exactement un** backend.
- **Décision :** Reporter la prise en charge de plusieurs backends par route. Dans la V2 :
  - une route référence un seul backend ;
  - un domaine peut posséder plusieurs routes ;
  - plusieurs routes peuvent référencer le même backend.

  La répartition de charge et la haute disponibilité sont hors périmètre. Une évolution ultérieure doit rester possible sans introduire dès maintenant une complexité inutile.
- **Justification :** Aucun besoin actuel (constat ci-dessus). Proportionnalité.
- **Conséquences fonctionnelles :** Aucune perte fonctionnelle pour les déclarations existantes.
- **Conséquences techniques :** La référence de backend d'une route est scalaire. Le modèle ne doit pas fermer la porte à une liste future, sans pour autant la prévoir (RC-LOT-04).
- **Composants du dépôt concernés :** `schemas/registry-entry.schema.json` (`backends[]`), `templates/fragment.caddy.j2` (boucle sur les backends), `tasks/registry_load.yml` (unicité de `backend_id`).
- **Dépendances avec les autres décisions :** Précise RC-CAND-002 et RC-CAND-003.
- **Points restant à spécifier :** Forme de la référence permettant une évolution future sans rupture (QO-01).

---

## RC-CAND-013 — Suppression de la notion d'environnement

- **Statut :** VALIDÉ
- **Option retenue :** Option non nommée dans la mission (décision unique)
- **Date de validation :** 2026-12-05
- **Contexte :** En V1, `environment_name` (inventaire) détermine `registry_path` (`registry/<environment>/`), le mode TLS et l'endpoint CA. Le préflight Git porte sur `registry/<environment>/`. `converge-route.yml` exige `-e environment=`.
- **Décision :** Supprimer la distinction staging/production dans le moteur générique. Le comportement du rôle doit être identique quelle que soit l'infrastructure cible. Supprimer les variables, chemins et branches conditionnelles qui ne servent qu'à cette distinction. Les applications de staging peuvent toujours être publiées par Repository Controller : leur caractère staging ne doit simplement entraîner aucun comportement particulier du moteur.
- **Justification :** (reformulation) Un moteur générique ne doit pas connaître la topologie de ses utilisateurs. La qualification passe désormais par des VM temporaires (RC-CAND-015).
- **Conséquences fonctionnelles :** Pour le moteur, chaque reverse proxy est une cible autonome avec sa propre configuration, sans qualification staging ou production. Cette décision porte **exclusivement** sur le comportement générique de Repository Controller V2. Elle ne préjuge pas de la topologie des infrastructures consommatrices. Pour Lavallée, il faut distinguer :
  - la topologie actuelle (deux reverse proxies, staging et production, constatée dans `inventories/`) ;
  - la topologie future, qui **n'a pas été arbitrée** et sera déterminée en RC-LOT-08 ;
  - le comportement du moteur, identique quel que soit le nombre de proxies.
- **Conséquences techniques :** Retrait de `environment_name`, du chemin `registry/<environment>/`, des branches `caddy_tls_mode`, de l'extra-var `environment` et du champ `environment` du journal de déploiement.
- **Composants du dépôt concernés :** `inventories/*/group_vars/proxy.yml`, `defaults/main.yml` (`registry_path`), `tasks/preflight.yml`, `tasks/converge_route.yml`, `tasks/deployment_log.yml`, `templates/fragment.caddy.j2` (en-tête), `templates/Caddyfile.j2`, `schemas/validate_registry.py` (répertoires codés en dur), `registry/{staging,production}/`, `README.md`, `CLAUDE.md` (règles 8 et 9).
- **Dépendances avec les autres décisions :** Compensée par RC-CAND-005 (l'identité de cible remplace l'environnement comme discriminant). Cohérent avec RC-CAND-011, RC-CAND-014 et RC-CAND-015.
- **Points restant à spécifier :** Topologie future des reverse proxies de Lavallée et organisation correspondante de ses configurations de publication dans son dépôt d'infrastructure (RC-LOT-08, hors du périmètre de cet arbitrage).

---

## RC-CAND-014 — Moteur générique mutualisé

- **Statut :** VALIDÉ
- **Option retenue :** B
- **Date de validation :** 2026-12-05
- **Contexte :** En V1, le dépôt contient à la fois le rôle et les données de Lavallée (inventaires, registres). Constat sur le poste : un fork (`repository-controller-gites`, divergé au commit `aa7bed8`) duplique le rôle pour une autre infrastructure (Gîtes). Cette duplication illustre l'intérêt d'un moteur mutualisé. La migration de Gîtes vers la V2 est toutefois **hors du périmètre actuel** : elle pourra faire l'objet d'une opération indépendante, sans lot dédié dans la feuille de route (précision du responsable, 2026-12-05).
- **Décision :** Repository Controller devient un moteur générique mutualisé, versionné indépendamment des infrastructures qui l'utilisent. Les configurations propres à Ranrupt et à Lavallée sont externalisées dans leurs dépôts d'infrastructure respectifs. Chaque infrastructure doit pouvoir sélectionner indépendamment une version du moteur. L'arborescence exacte et le mécanisme de distribution du rôle restent à spécifier.
- **Justification :** Mutualiser un seul moteur entre plusieurs infrastructures (mission § 1), au lieu de dupliquer le rôle.
- **Conséquences fonctionnelles :** Les déclarations, inventaires et identités de chaque infrastructure vivent dans son dépôt. Chaque infrastructure choisit quand changer de version du moteur.
- **Conséquences techniques :** `inventories/` et `registry/` sortent du dépôt moteur. Il faut un mécanisme de distribution versionnée (QO-08) et des données de test propres au moteur (fixtures). Les chemins du rôle ne doivent plus supposer `{{ playbook_dir }}/../registry` (`defaults/main.yml`).
- **Composants du dépôt concernés :** `inventories/**`, `registry/**`, `defaults/main.yml` (`registry_path`), `playbooks/*`, `meta/main.yml` (auteur et description propres à Lavallée), `ansible.cfg`, `.github/workflows/ci.yml` (`yamllint registry/ inventories/`), `README.md`, `CLAUDE.md`.
- **Dépendances avec les autres décisions :** Rend nécessaire RC-CAND-005. S'appuie sur RC-CAND-013. Conditionne RC-CAND-007 (validation utilisable par chaque dépôt d'infrastructure) et RC-CAND-015.
- **Points restant à spécifier :** Arborescence du moteur. Mécanisme de distribution (rôle, collection, dépôt Git référencé). Schéma de versionnement. Contrat d'interface entre le moteur et le dépôt d'infrastructure (QO-08, QO-15). Les consommateurs retenus restent Ranrupt (premier consommateur), puis Lavallée. *Précision r2 :* PREP-03-BIS (EXT-01 à EXT-08) précise l'externalisation des inventaires, transmis au moteur en paramètres. PREP-02 (GIT-06) impose que chaque infrastructure utilise une version explicitement identifiée du moteur.

---

## RC-CAND-015 — Qualification du rôle

- **Statut :** VALIDÉ
- **Option retenue :** B
- **Date de validation :** 2026-12-05
- **Contexte :** En V1, la qualification repose sur `tests/run_tests.sh`, qui s'exécute dans un espace jetable avec un binaire Caddy extrait par Docker, sans `become`, avec `install.yml` remplacé par un stub. Elle repose aussi sur une VM staging permanente (`vm-proxy-staging`).
- **Décision :** Utiliser des VM temporaires sur le Tuxedo pour qualifier Repository Controller, en complément des tests automatisés dans la CI. Ne pas maintenir de VM staging permanente destinée exclusivement à la qualification du rôle. La qualification doit notamment couvrir la validation déclarative, la génération du Caddyfile, l'installation, la convergence, l'idempotence et le rollback.
- **Justification :** Le Tuxedo est le laboratoire de développement des rôles Ansible (mission § 3.3). Un staging permanent n'est plus nécessaire à la qualification.
- **Conséquences fonctionnelles :** Aucune pour les infrastructures cibles.
- **Conséquences techniques :** Il faut une procédure reproductible de création et de destruction des VM sur le Tuxedo (hors périmètre du rôle). Il faut des scénarios couvrant les six domaines cités, notamment l'installation réelle, qui est remplacée par un stub en V1, et le rollback, absent en V1. Il faut aussi une stratégie TLS sans CA interne (QO-12).
- **Orientation de travail proposée lors de la revue (responsable du projet, 2026-12-05 — non une spécification) :**
  - **N1 — qualification déclarative** (Tuxedo et CI) : validation structurelle et sémantique, intégrité des références, normalisation, génération déterministe du Caddyfile ;
  - **N2 — qualification opérationnelle** (VM temporaires du Tuxedo) : installation réelle, vérification de l'identité de la cible, convergence, idempotence, `caddy validate`, reload conditionnel, rollback automatique, gestion des erreurs ;
  - **N3 — qualification en conditions réelles** (intégration Ranrupt, RC-LOT-07) : DNS public, obtention des certificats ACME, fonctionnement HTTPS, redirections HTTP→HTTPS, accessibilité des services publiés.

  Cette répartition sert de base à la stratégie de qualification spécifiée en RC-LOT-04. Elle ne réintroduit aucune CA interne (voir RC-CAND-011).
- **Composants du dépôt concernés :** `tests/run_tests.sh`, `tests/check_become.py`, `.github/workflows/ci.yml`, `inventories/staging/` (VM permanente).
- **Dépendances avec les autres décisions :** Contrainte par RC-CAND-011 (pas de CA interne) et RC-CAND-013. Qualifie RC-CAND-010. Exécutée en RC-LOT-06. Les tests opérationnels utilisent des données de laboratoire isolées et fictives (SOT-04, EXT-06).
- **Points restant à spécifier :** Modalités TLS sur les VM temporaires (niveau N2), sans CA interne dans le rôle. Moyen de provoquer un échec du reload pour tester le rollback. Outillage (Molecule ou scripts) (QO-12).

---

## RC-CAND-016 — Suppression de la détection des fragments obsolètes

- **Statut :** VALIDÉ
- **Option retenue :** Option non nommée dans la mission (décision unique)
- **Date de validation :** 2026-12-05
- **Contexte :** En V1, `tasks/main.yml` lit l'en-tête `managed-by` / `project-name` / `service-id` de chaque `*.caddy` actif (`find` + `slurp` + `regex_search`) pour exclure les fragments orphelins. Les fichiers sans en-tête sont signalés mais conservés.
- **Décision :** Supprimer le mécanisme spécifique de détection et de nettoyage des fragments obsolètes. La disparition des services retirés du registre doit être obtenue naturellement par la reconstruction intégrale de la configuration.
- **Justification :** Le mécanisme devient inutile avec RC-CAND-017 et RC-CAND-019.
- **Conséquences fonctionnelles :** Retirer une déclaration retire le service à la convergence suivante, sans traitement particulier.
- **Conséquences techniques :** Suppression d'environ 50 lignes de `main.yml` et des tests « nettoyage des orphelins ». La tolérance V1 envers les fichiers `*.caddy` non gérés disparaît aussi (voir RC-CAND-018 et le rapport, § 4.5).
- **Composants du dépôt concernés :** `tasks/main.yml`, `tasks/candidate_build.yml` (`caddy_candidate_fragments_to_remove`), `tests/run_tests.sh`.
- **Dépendances avec les autres décisions :** Découle de RC-CAND-017 et RC-CAND-019.
- **Points restant à spécifier :** Sort des fichiers V1 résiduels (`conf.d/`, `conf.d.previous/`) sur les proxies Lavallée lors de la migration (QO-24). L'inventaire correspondant (INV-04, INV-05, INV-09) est reporté en RC-LOT-08 (PREP-05).

---

## RC-CAND-017 — Reconstruction intégrale de la configuration

- **Statut :** VALIDÉ
- **Option retenue :** Option non nommée dans la mission (décision unique)
- **Date de validation :** 2026-12-05
- **Contexte :** En V1, l'espace candidat part d'une **copie de l'espace actif** (`candidate_build.yml` : copie `remote_src` de `conf.d/`), puis applique les changements.
- **Décision :** Reconstruire intégralement la configuration candidate à chaque convergence à partir des déclarations. Ne pas utiliser la configuration active comme base de génération. La configuration active reste utilisée pour la comparaison et la sauvegarde avant le déploiement.
- **Justification :** (reformulation) Une configuration générée à partir des seules déclarations est reproductible et ne peut pas hériter d'un état divergent.
- **Conséquences fonctionnelles :** Le contenu du Caddyfile généré est entièrement déterminé par les déclarations et la version du moteur. Ce contenu ne doit pas être assimilé à l'ensemble de l'état opérationnel du proxy. *(Formulation corrigée en r2, OBS-R1-02.)*
- **Conséquences techniques :** Le principe de copie de `candidate_build.yml` est abandonné. La configuration active n'est lue que pour la comparaison et la sauvegarde.
- **Composants du dépôt concernés :** `tasks/candidate_build.yml`, `tasks/candidate_apply.yml`.
- **Dépendances avec les autres décisions :** Socle de RC-CAND-004, RC-CAND-016 et RC-CAND-019. Utilisée par RC-CAND-010.
- **Points restant à spécifier :** Paramètres d'entrée nécessaires à la génération déterministe, à préciser en RC-LOT-04. Déterminisme de la génération (QO-09).

---

## RC-CAND-018 — Propriété exclusive de la configuration générée

- **Statut :** VALIDÉ
- **Option retenue :** Option non nommée dans la mission (décision unique)
- **Date de validation :** 2026-12-05
- **Contexte :** En V1, le Caddyfile principal est statique (`import conf.d/*.caddy`). Un `*.caddy` manuel sans en-tête est toléré et chargé par Caddy, sans être géré.
- **Décision :** Repository Controller est l'unique propriétaire du Caddyfile qu'il génère. Aucune modification manuelle de ce fichier n'est autorisée. Toute modification fonctionnelle doit provenir des déclarations administratives.
- **Justification :** (reformulation) Garantir que les déclarations sont la seule source de la configuration en service.
- **Conséquences fonctionnelles :** Les modifications manuelles du Caddyfile peuvent être perdues lors d'une convergence. Les éventuels mécanismes de signalement des divergences restent à spécifier en RC-LOT-04 *(formulation harmonisée en r3 avec la correction OBS-R2-05 du rapport ; aucune décision d'implémenter une détection supplémentaire)*. Une configuration Caddy qui n'est pas exprimable dans le modèle ne peut pas coexister dans le Caddyfile géré.
- **Conséquences techniques :** Le moteur écrit le fichier dans son intégralité. Le mécanisme V1 de tolérance des fichiers non gérés n'a plus d'équivalent.
- **Composants du dépôt concernés :** `templates/Caddyfile.j2`, `tasks/install.yml` (dépôt du fichier principal), `tasks/main.yml` (traitement des fichiers sans en-tête).
- **Dépendances avec les autres décisions :** Nécessaire à RC-CAND-017 et RC-CAND-019. Incidence directe sur la migration de Lavallée (inventaire préalable des fichiers manuels éventuels, voir le rapport, § 4.5).
- **Points restant à spécifier :** Chemin du Caddyfile géré (celui du service systemd du paquet ou un autre). Signalisation « fichier généré » dans le contenu. Emplacement des options globales Caddy, comme le contact ACME (QO-21, QO-22).

---

## RC-CAND-019 — Caddyfile unique

- **Statut :** VALIDÉ
- **Option retenue :** Option non nommée dans la mission (décision unique)
- **Date de validation :** 2026-12-05
- **Contexte :** En V1, il y a un fichier principal et un fragment par service publié dans `conf.d/`. La règle « un fragment par service et non par route » (CLAUDE.md règle 4) vient des adresses de site dupliquées que rejette `caddy validate`.
- **Décision :** Abandonner la génération de fragments multiples. Générer un Caddyfile unique contenant l'intégralité de la configuration administrée par Repository Controller. Supprimer les mécanismes qui ne servent qu'à la gestion des fragments.
- **Justification :** (reformulation) Avec la reconstruction intégrale, les fragments n'apportent plus rien et imposent nommage, en-têtes, détection des orphelins et bascule de répertoire.
- **Conséquences fonctionnelles :** Il n'y a qu'un fichier de configuration à comparer, sauvegarder et restaurer.
- **Conséquences techniques :** Suppression de `fragment_render.yml`, `fragment.caddy.j2`, de l'en-tête auto-descriptif, du nommage `__` et de la bascule `conf.d`. Le template unique doit regrouper les routes par adresse de site (domaine:port) pour éviter les doublons. La logique de rendu des routes de `fragment.caddy.j2` reste une connaissance réutilisable (`handle_path` pour la suppression de préfixe, `redir *` pour les redirections, voir le commit `64c2529`).
- **Composants du dépôt concernés :** `tasks/fragment_render.yml`, `templates/fragment.caddy.j2`, `templates/Caddyfile.j2`, `tasks/candidate_*.yml`, `tasks/main.yml`, `defaults/main.yml` (`caddy_conf_d_dir`, `caddy_candidate_dir`), `README.md` (§ « Absence d'index d'artefacts »), `CLAUDE.md` (règles 3 et 4).
- **Dépendances avec les autres décisions :** Rend RC-CAND-009 sans objet. Forme un tout avec RC-CAND-004, RC-CAND-016, RC-CAND-017 et RC-CAND-018. Simplifie RC-CAND-010.
- **Points restant à spécifier :** Ordre déterministe des blocs de site et des routes. Contenu d'un éventuel en-tête sans horodatage (QO-05, QO-09).

---

# Arbitrages préparatoires (revue de la révision r1)

Ces sept arbitrages ont été validés par le responsable du projet lors de la revue de la révision r1. Ils organisent la transition : archivage Git, branches, sources de données, documentation et gouvernance. Ils **complètent** les 21 entrées architecturales ci-dessus. Ils n'en modifient, n'en fusionnent ni n'en rouvrent aucune. Leur structure est allégée : pas de champ « composants », car ils portent sur l'organisation du travail et non sur le code.

Les champs **Statut**, **Option retenue** et **Décision** reprennent les décisions humaines de la mission de consolidation finale. Les champs **Conséquences**, **Liens** et **Points restant à spécifier** relèvent de l'analyse de consolidation.

---

## PREP-01 — Tag de référence V1

- **Statut :** VALIDÉ
- **Option retenue :** C
- **Date de validation :** 2026-12-05
- **Contexte :** RC-CAND-008 exige un tag identifiant la V1 avant la refactorisation, sans en fixer le nom. Le dépôt ne comporte aucun tag. HEAD de `main` et `origin/main` est `7106c66`.
- **Décision :** Créer ultérieurement un tag annoté nommé `v1-baseline` sur le commit historique de référence `7106c6628cc07da8bb8a5861e6390960d2d23900`. Ce tag :
  - identifie l'état historique du moteur avant la refactorisation ;
  - ne constitue pas une certification de qualité de la V1 ;
  - ne constitue pas une release sémantique ;
  - ne doit pas être déplacé après sa création ;
  - ne contient pas les nouveaux livrables documentaires RC-LOT-01 et RC-LOT-02.

  La correspondance entre le commit, l'archive auditée et les références Git disponibles doit être vérifiée dans la mesure du possible. Les incertitudes restantes doivent être documentées. Le tag n'est pas créé pendant RC-LOT-02.
- **Conséquences :** La proposition r1 `v1.0.0` est abandonnée. La création du tag ne dépend pas d'une qualification V1 réussie : RC-LOT-03 qualifie la V1 **à partir** de ce tag. Les incertitudes (statut CI non vérifié, version déployée sur Lavallée inconnue, documents amont absents, correspondance archive ↔ commit probable mais non prouvée) sont consignées dans l'annotation proposée (rapport, § 6).
- **Liens :** Réalise une partie de RC-CAND-008. Fondement de PREP-02 (GIT-03), de PREP-03 (SOT-01) et de PREP-04 (DOC-06).
- **Points restant à spécifier :** Aucun. *(r3)* L'annotation définitive a été validée par le responsable (REV-R2-03, observations OBS-R2-07 à OBS-R2-09) et est reproduite au rapport, § 6.4. Le tag n'est pas encore créé.

---

## PREP-02 — Stratégie de branches Git

- **Statut :** VALIDÉ
- **Option retenue :** B
- **Date de validation :** 2026-12-05
- **Contexte :** Un clone opérationnel probable de Lavallée suit `origin/main` (rapport, OBS-08). La r1 proposait une branche `v1-maintenance` et une branche `v2/refactor`.
- **Décision :** La branche `main` conserve la V1 jusqu'à la qualification de la V2 et l'autorisation humaine explicite de fusion. Une branche temporaire `refactor-v2` sera créée **après** le commit documentaire de clôture de RC-LOT-02. Règles :
  - **GIT-01** : `main` conserve la V1 jusqu'à la qualification de la V2 ;
  - **GIT-02** : les travaux de refactorisation sont réalisés sur `refactor-v2` ;
  - **GIT-03** : le tag `v1-baseline` reste immuable ;
  - **GIT-04** : toute fusion dans `main` nécessite une validation humaine ;
  - **GIT-05** : Claude ne réalise aucun commit, tag, push ou merge ;
  - **GIT-06** : les infrastructures consommatrices utilisent une version explicitement identifiée du moteur ;
  - **GIT-07** : aucune branche permanente de maintenance V1 n'est créée par anticipation.

  La qualification V1 utilise la référence historique `v1-baseline`. Les travaux et livrables de qualification sont réalisés sur `refactor-v2`, sans altérer la référence historique. La fusion de la V2 dans `main` ne pourra intervenir qu'après RC-LOT-06 et une validation humaine explicite. Avant cette fusion, il faut vérifier que les consommateurs encore dépendants de la V1 ne risquent pas de récupérer une V2 incompatible. Aucune branche n'est créée pendant RC-LOT-02.
- **Complément validé (r3, responsable, 2026-12-06) :** La branche `refactor-v2` est créée à partir du commit documentaire de clôture de RC-LOT-02 sur `main`, et non directement à partir du commit historique désigné par `v1-baseline`. Il faut distinguer :
  - `v1-baseline` : la référence historique à qualifier ;
  - `main` après le commit documentaire : la base de création de `refactor-v2` ;
  - `refactor-v2` : la branche de qualification, de conception et de refactorisation ;
  - l'espace de travail isolé utilisé pour qualifier le contenu historique du tag.

  La vérification technique du SHA du commit documentaire avant la création de la branche reste nécessaire. Elle ne constitue pas un nouvel arbitrage. Les autres dispositions de PREP-02 sont inchangées.
- **Conséquences :** La proposition r1 `v1-maintenance` est abandonnée (GIT-07), et `v2/refactor` est remplacé par `refactor-v2`. Le commit documentaire de clôture de RC-LOT-02 est réalisé sur `main` : il n'ajoute que de la documentation et ne modifie pas le moteur V1. Le clone local `../repository-controler-lavallee`, dont le caractère opérationnel est probable mais non démontré, suit aujourd'hui `main` (observation Git locale). Ce n'est pas une « version explicitement identifiée » au sens de GIT-06. Ce point devra être traité avant la fusion (QO-16).
- **Liens :** Précise RC-CAND-008 et RC-CAND-014. S'appuie sur PREP-01.
- **Points restant à spécifier :** Modalités de la vérification des consommateurs avant fusion (QO-16). Moyen technique de l'espace de travail isolé de qualification (à préciser dans la mission RC-LOT-03). *(r3 : le commit de base de `refactor-v2` n'est plus un point ouvert, voir le complément validé.)*

---

## PREP-03 — Source de vérité des adresses

- **Statut :** VALIDÉ
- **Option retenue :** C
- **Date de validation :** 2026-12-05
- **Contexte :** Les adresses des VM proxy diffèrent entre `MIGRATION-NOTES.md` et les inventaires (OBS-04). Le backend de `lavallee-website` en production a la même adresse que le proxy staging (OBS-05). La r1 posait la question QO-27.
- **Décision :** Séparer la référence déclarative historique de la réalité opérationnelle. Règles :
  - **SOT-01** : `v1-baseline` constitue la référence historique de qualification ;
  - **SOT-02** : les données historiques ne sont pas corrigées pour les besoins de la qualification ;
  - **SOT-03** : `MIGRATION-NOTES.md` ne constitue pas une source d'adresses opérationnelles ;
  - **SOT-04** : les tests opérationnels utilisent des données de laboratoire isolées ;
  - **SOT-05** : les adresses de Lavallée sont vérifiées avant leur migration vers la V2 ;
  - **SOT-06** : les divergences non résolues de Lavallée ne bloquent pas le développement de la V2 ni son intégration dans Ranrupt.

  Les déclarations historiques peuvent être utilisées hors ligne pour produire un corpus de référence. Elles ne doivent pas être utilisées pour déclencher une convergence vers une infrastructure réelle.
- **Conséquences :** QO-27 est résolue sur le plan méthodologique. OBS-04 et OBS-05 restent ouvertes sur le plan opérationnel jusqu'à leur vérification en RC-LOT-08 (INV-02). Elles ne conditionnent plus l'entrée en RC-LOT-03.
- **Liens :** S'appuie sur PREP-01. Complété par PREP-03-BIS (EXT-06) et PREP-05 (INV-02).
- **Points restant à spécifier :** Emplacement et nature du corpus de référence issu des déclarations historiques : données réelles ou rendues anonymes, dans le dépôt du moteur ou hors de celui-ci (QO-30, rapport § 10).

---

## PREP-03-BIS — Externalisation des inventaires

- **Statut :** VALIDÉ
- **Option retenue :** C
- **Date de validation :** 2026-12-05
- **Contexte :** RC-CAND-014 externalise les configurations propres à chaque infrastructure, sans préciser le sort des inventaires. En V1, `inventories/` et `registry/` vivent dans le dépôt du moteur.
- **Décision :** Un moteur générique unique est maintenu indépendamment des infrastructures qui l'utilisent. Chaque infrastructure dispose de son propre dépôt de configuration. Les inventaires opérationnels ne sont pas suivis dans le dépôt du moteur générique : ils restent versionnés dans les dépôts d'infrastructure correspondants. Les secrets et les éventuelles surcharges locales sont gérés séparément. Règles :
  - **EXT-01** : un seul dépôt contient le moteur générique ;
  - **EXT-02** : aucun inventaire opérationnel n'est versionné dans le dépôt du moteur V2 ;
  - **EXT-03** : chaque infrastructure possède ses propres inventaires et déclarations ;
  - **EXT-04** : les chemins des fichiers de configuration sont transmis au moteur en paramètres ;
  - **EXT-05** : le moteur ne contient aucune référence codée en dur à une infrastructure ;
  - **EXT-06** : les données utilisées pour les tests opérationnels du moteur sont fictives ;
  - **EXT-07** : les configurations d'infrastructure restent versionnées indépendamment du moteur ;
  - **EXT-08** : les secrets et les éventuelles surcharges locales sont gérés séparément.

  Trois catégories de données sont distinguées :
  1. l'inventaire Ansible des machines administrées ;
  2. l'inventaire central des backends, qui associe un identifiant à un hôte et un port ;
  3. le registre des services publiés.

  Les noms d'hôtes et les adresses IP doivent pouvoir être déclarés indépendamment du moteur. La transition future des adresses IP vers le DNS interne ne doit nécessiter de modification ni du code du moteur, ni des déclarations de publication, lorsque seul l'hôte du backend change. L'arborescence exacte, les noms de variables, les formats YAML et les interfaces de transmission des paramètres seront définis en RC-LOT-04. L'externalisation n'est pas implémentée maintenant. Les déclarations historiques V1 restent accessibles par le tag de référence. La conservation du corpus historique pour les tests de non-régression ne doit pas être confondue avec le maintien d'inventaires opérationnels dans le moteur V2.
- **Conséquences :** `inventories/` et `registry/` seront retirés de la branche V2 lors de l'implémentation. Ils restent accessibles par `v1-baseline`. Les trois catégories reprennent la séparation de RP-10 (inventaire des backends indépendant de l'inventaire Ansible) et de RC-CAND-003 (hôte en IPv4 ou en nom DNS).
- **Liens :** Précise RC-CAND-014, RP-10 et RC-CAND-003. Compatible avec RC-CAND-005 : l'identité déclarée dans l'inventaire Ansible et dans la configuration de publication vit dans le dépôt d'infrastructure.
- **Points restant à spécifier :** Arborescence des dépôts d'infrastructure, noms de variables, formats, interface de passage des chemins, gestion des secrets et des surcharges (QO-02, QO-08). Statut du corpus de non-régression au regard d'EXT-02, EXT-05 et EXT-06 (QO-30).

---

## PREP-04 — Versionnement du rapport d'audit RC-LOT-01

- **Statut :** VALIDÉ
- **Option retenue :** C
- **Date de validation :** 2026-12-05
- **Contexte :** Le rapport RC-LOT-01 n'était pas versionné (proposition PA-01 de la r1).
- **Décision :** Le rapport original RC-LOT-01 est versionné avec des métadonnées de provenance, à l'emplacement `docs/lots/RC-LOT-01-audit.md`. Règles :
  - **DOC-01** : le rapport original RC-LOT-01 est versionné ;
  - **DOC-02** : son contenu historique est conservé sans réécriture ;
  - **DOC-03** : des métadonnées de provenance sont ajoutées ;
  - **DOC-04** : le rapport est explicitement déclaré non normatif ;
  - **DOC-05** : le rapport est intégré avant RC-LOT-03 ;
  - **DOC-06** : le tag `v1-baseline` n'est pas modifié ;
  - **DOC-07** : aucun nouvel audit n'est nécessaire pour cette opération ;
  - **DOC-08** : le responsable réalise lui-même les opérations Git.
- **Conséquences :** Le fichier `docs/lots/RC-LOT-01-audit.md` a été créé lors de la consolidation r2 à partir du rapport fourni par le responsable (`docs/RC-LOT-01-rapport-audit.md`, non suivi). Il est en attente de versionnement par le responsable. Le texte historique est identique octet pour octet à l'original. PA-01 est réalisée côté documentaire.
- **Liens :** S'appuie sur PREP-01 (DOC-06) et PREP-02 (GIT-05). Applique GOV-09 (PREP-06).
- **Points restant à spécifier :** Rédacteur de l'audit, non indiqué dans l'original. *(r3)* Le responsable a confirmé par comparaison directe l'identité des deux exemplaires du rapport (OBS-13). Lors du contrôle préalable de la r3, la copie source non suivie `docs/RC-LOT-01-rapport-audit.md` n'était plus présente dans le working tree. Claude ne l'a ni déplacée ni supprimée.

---

## PREP-05 — Inventaire opérationnel des proxies Lavallée

- **Statut :** VALIDÉ
- **Option retenue :** B
- **Date de validation :** 2026-12-05
- **Contexte :** La r1 proposait un inventaire en lecture seule de `/etc/caddy/` sur les proxies Lavallée pendant RC-LOT-03 (QO-24).
- **Décision :** Reporter intégralement l'inventaire opérationnel des proxies Lavallée à RC-LOT-08. Aucune intervention distante sur les proxies Lavallée n'est autorisée pendant RC-LOT-03. Les contrôles suivants sont transférés dans les prérequis de RC-LOT-08 :
  - **INV-01** : identification des reverse proxies réellement en service ;
  - **INV-02** : vérification des adresses IP et noms d'hôtes ;
  - **INV-03** : identification de la version de Caddy ;
  - **INV-04** : inventaire des fichiers sous `/etc/caddy/` ;
  - **INV-05** : identification des fragments générés et manuels ;
  - **INV-06** : comparaison entre configuration déclarée et déployée ;
  - **INV-07** : recherche de la version du moteur ayant généré les fragments ;
  - **INV-08** : identification des services devant être conservés ;
  - **INV-09** : identification des fichiers et mécanismes devenus obsolètes ;
  - **INV-10** : production d'un rapport préalable à la migration.

  Cet inventaire sera réalisé en lecture seule et nécessitera une autorisation humaine distincte. La vérification des dépendances Git de Lavallée avant la fusion de la V2 dans `main` reste nécessaire. Elle ne doit pas être confondue avec l'inventaire opérationnel des proxies.
- **Conséquences :** QO-24 passe de RC-LOT-03 à RC-LOT-08. OBS-04, OBS-05 et la partie « commit déployé » d'OBS-10 sont vérifiées en RC-LOT-08 (INV-02, INV-07). Les conditions d'entrée et les livrables de RC-LOT-03 ne comportent plus d'inventaire Lavallée.
- **Liens :** Complète PREP-03 (SOT-05). Distinct de la vérification préalable à la fusion (PREP-02, QO-16). Lié à RC-CAND-016 et RC-CAND-018.
- **Points restant à spécifier :** Méthode et outillage de l'inventaire en lecture seule (préparation de RC-LOT-08).

---

## PREP-06 — Réécriture progressive de `CLAUDE.md`

- **Statut :** VALIDÉ
- **Option retenue :** C
- **Date de validation :** 2026-12-05
- **Contexte :** `CLAUDE.md` décrit la V1 et fait de 04E l'« autorité absolue » (rapport, § 9). RC-CAND-008 exige sa réécriture sans en fixer le moment.
- **Décision :** Adopter une transition documentaire progressive :
  1. RC-LOT-02 : conserver le fichier V1 sur `main` et préparer les instructions transitoires ;
  2. RC-LOT-03 : appliquer les instructions transitoires sur `refactor-v2` ;
  3. entrée de RC-LOT-04 : réécrire `CLAUDE.md` pour encadrer la conception V2 ;
  4. clôture de RC-LOT-04 : finaliser `CLAUDE.md` à partir des spécifications validées.

  Le futur `CLAUDE.md` définit la gouvernance du travail assisté par IA et ne duplique pas les spécifications du moteur. Règles :
  - **GOV-01** : aucune décision architecturale sans validation humaine ;
  - **GOV-02** : signaler toute contradiction documentaire et suspendre les actions concernées ;
  - **GOV-03** : ne pas inventer d'exigence pour combler une lacune documentaire ;
  - **GOV-04** : aucun commit, tag, push, merge ou nettoyage Git réalisé par Claude ;
  - **GOV-05** : respecter strictement le périmètre du lot et de la mission ;
  - **GOV-06** : toute intervention sur une infrastructure réelle nécessite une autorisation distincte ;
  - **GOV-07** : accompagner les modifications de preuves de qualification adaptées ;
  - **GOV-08** : exposer les défauts, limites, hypothèses et décisions non validées ;
  - **GOV-09** : les rapports historiques ne peuvent pas introduire de nouvelles exigences ;
  - **GOV-10** : la clôture d'un lot relève exclusivement du responsable ;
  - **GOV-11** : `CLAUDE.md` référence les spécifications sans les dupliquer.

  Structure cible : 1. Mission du dépôt ; 2. Autorité documentaire ; 3. Gouvernance humaine ; 4. Discipline Git ; 5. Méthode de travail ; 6. Sécurité opérationnelle ; 7. Qualification ; 8. Rapports de mission. Les règles techniques non encore arbitrées ne sont pas intégrées comme exigences V2 : en particulier, QO-17 à QO-20 restent ouvertes. `CLAUDE.md` n'est pas modifié pendant RC-LOT-02.
- **Complément validé (r3, responsable, 2026-12-06 — OBS-R2-11, option B) :** Les instructions transitoires **remplacent intégralement** `CLAUDE.md` sur `refactor-v2`. Le calendrier devient :

  | Étape | Branche | Action |
  | --- | --- | --- |
  | RC-LOT-02 | `main` | Conservation du `CLAUDE.md` V1 sans modification |
  | Ouverture de RC-LOT-03 | `refactor-v2` | Remplacement intégral par les instructions transitoires validées |
  | Entrée de RC-LOT-04 | `refactor-v2` | Réécriture pour encadrer la conception V2 |
  | Clôture de RC-LOT-04 | `refactor-v2` | Finalisation à partir des spécifications V2 validées |

  Le `CLAUDE.md` historique reste accessible depuis le tag `v1-baseline` et depuis `main` pendant la transition. Son remplacement effectif n'est pas autorisé pendant RC-LOT-02.
- **Conséquences :** Les instructions transitoires pour RC-LOT-03 figurent au rapport, § 9.4. Elles remplaceront intégralement `CLAUDE.md` sur `refactor-v2` à l'ouverture de RC-LOT-03. Le `CLAUDE.md` V1 reste en vigueur sur `main`.
- **Liens :** Réalise une partie de RC-CAND-008. GOV-04 reprend GIT-05.
- **Points restant à spécifier :** Aucun sur le principe. *(r3)* Le texte des instructions transitoires a été validé par le responsable (REV-R2-04) sous réserve des observations OBS-R2-10 à OBS-R2-13, intégrées en r3. Sa validation finale relève du responsable.

---

## Annexe — Correspondance avec les règles et décisions V1 remplacées

| Élément V1 | Source V1 | Remplacé ou rendu caduc par |
| --- | --- | --- |
| Deux playbooks publics (`converge-proxy.yml`, `converge-route.yml`) | CLAUDE.md règle 2, 04E § 5 | RC-CAND-004 |
| Aucun fichier d'état hors fragments | CLAUDE.md règle 3, 04E § 12 (ARCH-CAND-022) | RC-CAND-005 (fichier d'identité), RC-CAND-010 (sauvegarde), RC-CAND-019 (plus de fragments) |
| Un fragment par service publié | CLAUDE.md règle 4, 04E § 8.3 | RC-CAND-019, RC-CAND-009 |
| Transport backend exclusivement HTTP, pas de champ `protocol` | CLAUDE.md règle 5, 04E § 6.7 | **Maintenu** par RC-CAND-006 |
| Format `[a-z0-9-]+`, `_` interdit | CLAUDE.md règle 6, 04E § 6.11 | Justification caduque (RC-CAND-009). Format V2 à définir en RC-LOT-04 |
| Debian / Ubuntu exclusivement | CLAUDE.md règle 7, 04E § 3.1 | **Non traité** par les arbitrages (QO-19) |
| Préflight de propreté Git sur `registry/<environment>/` | CLAUDE.md règle 8, 04E § 9.5 | Chemin caduc (RC-CAND-013, RC-CAND-014). **Principe non traité** (QO-17) |
| Garde humaine production | CLAUDE.md règle 9 | À transposer vers les dépôts d'infrastructure. Complétée techniquement par RC-CAND-005. Principe de gouvernance repris par GOV-06 (PREP-06) |
| Inventaires et registre Lavallée dans le dépôt du moteur | Structure du dépôt V1 | RC-CAND-014, PREP-03-BIS (EXT-02). Accessibles par `v1-baseline` |
| Aucune écriture dans le registre | CLAUDE.md règle 1, 04E § 9.4 | **Non traité explicitement** (QO-18) |
| CA interne staging et endpoint `root.crt` | 04E § 10.1–10.2 | RC-CAND-011 |
| `frontend_protocol` | 04E § 6.5 | RC-CAND-006 |
| Plusieurs backends par route | 04E § 6.12.5 | RC-CAND-012 (reporté) |
| Séparation staging / production | 04E § 2, § 6.2 | RC-CAND-013 |
| Journal de déploiement append-only côté contrôleur | 04E § 9.7 | **Non traité explicitement** (QO-20) |
| Échec du reload non annulé, relance manuelle | 04E § 9.6 | RC-CAND-010 (rollback automatique) |

« Non traité » signifie : ni supprimé, ni reconduit. Les quatre règles concernées (QO-17 à QO-20) restent ouvertes et seront traitées en RC-LOT-04, selon le principe d'une complexité proportionnée aux besoins opérationnels réels.
