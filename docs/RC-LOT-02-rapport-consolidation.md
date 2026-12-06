# RC-LOT-02 — Rapport de consolidation des arbitrages et préparation de la V2

## Métadonnées

| Champ | Valeur |
| --- | --- |
| Lot | RC-LOT-02 — Arbitrages architecturaux et consolidation documentaire |
| Date | 2026-12-05 |
| Rédacteur | Claude (consolidation, sans pouvoir de décision) |
| Destinataire | Responsable du projet Repository Controller |
| Dépôt analysé | `repository-controler`, branche `main`, commit `7106c6628cc07da8bb8a5861e6390960d2d23900` |
| Documents associés | `docs/RC-LOT-02-registre-arbitrages.md` (r3) ; `docs/lots/RC-LOT-01-audit.md` (rapport historique intégré, non normatif) |
| Statut | Proposé (r3). La validation documentaire finale et la clôture du lot relèvent exclusivement du responsable du projet |
| Révision r1 | 2026-12-05 — retour de revue du responsable intégré : topologie Lavallée (RC-CAND-013), neutralité des règles V1 non arbitrées (QO-17 à QO-20), orientation de qualification N1/N2/N3, périmètre Gîtes (QO-25 close). Aucune décision ni option modifiée |
| Révision r2 | 2026-12-05 — consolidation finale : intégration des sept arbitrages préparatoires (PREP-01 à PREP-06, dont PREP-03-BIS), corrections OBS-R1-01 à OBS-R1-03 (registre), intégration du rapport RC-LOT-01, refonte des § 6 (procédure Git), § 9 (transition `CLAUDE.md`), § 10 (questions), § 11 (risques), § 12 (RC-LOT-03 et prérequis RC-LOT-08) et § 13-14. Correction de dénombrements erronés de la r1 (§ 2.2, § 12.3). Aucune décision architecturale modifiée |
| Révision r3 | 2026-12-06 — intégration de la revue r2 du responsable : treize observations OBS-R2-01 à OBS-R2-13 (risques, annotation du tag, instructions transitoires), harmonisation de PREP-02 (base de création de `refactor-v2`), complément validé de PREP-06 (remplacement intégral de `CLAUDE.md`), constat OBS-13. Aucune décision architecturale modifiée |
| Finalisation rédactionnelle de la r3 | 2026-12-06 — après la revue indépendante de la r3 (REV-R3-01 à REV-R3-04, tous validés) : corrections FIN-01 à FIN-08. Références aux livrables actuels (métadonnées, § 6.3, § 12.7), message de commit documentaire, clarification d'OBS-09, validation des dénombrements d'OBS-12 (R8 levée), statut du clone Lavallée (OBS-08, RA-15). Aucun champ normatif ni complément validé modifié. Pas de révision r4 |

### Trace de la revue r2 (responsable du projet)

| Contrôle | Résultat communiqué | Traitement en r3 |
| --- | --- | --- |
| OBS-13 — intégrité du rapport historique RC-LOT-01 | Validé par comparaison directe des fichiers | Enregistré (OBS-13, § 2.4) |
| REV-R2-01 — comparaison des décisions architecturales r1/r2 | Validé sans réserve | 63 champs normatifs inchangés en r3 (comparaison automatisée r2/r3) |
| REV-R2-02 — classification des 18 risques | Validé sous réserve d'OBS-R2-01 à OBS-R2-06 | Corrections intégrées (§ 4.1, § 4.2, § 4.3, § 4.6, § 11). Classement 7 / 7 / 4 conservé |
| REV-R2-03 — annotation du tag `v1-baseline` | Validé, nouvelle annotation adoptée (OBS-R2-07 à OBS-R2-09) | Texte validé reproduit au § 6.4 |
| REV-R2-04 — instructions transitoires de `CLAUDE.md` | Validé sous réserve d'OBS-R2-10 à OBS-R2-13 | Corrections intégrées (§ 9.3, § 9.4) |

Compléments validés par le responsable lors de cette revue : base de création de `refactor-v2` (PREP-02) et remplacement intégral de `CLAUDE.md` (PREP-06, option B). Ils sont consignés au registre dans un champ distinct « Complément validé (r3) ».

### Identifiants utilisés dans ce rapport

| Préfixe | Signification |
| --- | --- |
| `OBS-xx` | Constat sur l'état réel du dépôt ou du poste |
| `COH-xx` | Point de l'analyse de cohérence |
| `QO-xx` | Question technique, affectée à un lot (statut : ouverte, partiellement résolue, résolue, close) |
| `RA-xx` | Risque opérationnel recensé. Le § 11 distingue les risques effectivement acceptés, ceux qui découlent de choix validés et ceux qui restent à arbitrer |
| `DEF-xx` | Défaut, limite ou écart V1 à confirmer en RC-LOT-03 |
| `PA-xx` | Simple proposition d'amélioration, non bloquante |
| `PREP-xx` | Arbitrage préparatoire validé (registre, section distincte). Règles associées : `GIT-`, `SOT-`, `EXT-`, `DOC-`, `INV-`, `GOV-` |
| `RT-xx` | Risque technique identifié par le rapport historique RC-LOT-01 (§ 13 de ce rapport) |

---

## 1. Résumé exécutif

- Les **20 décisions validées** et la décision **sans objet** (RC-CAND-009) sont retranscrites dans `docs/RC-LOT-02-registre-arbitrages.md`. Chaque entrée sépare la décision validée de l'analyse de consolidation.
- **Aucune contradiction architecturale réelle** n'a été identifiée entre les arbitrages, et donc aucune contradiction bloquante. Les six croisements demandés sont cohérents (§ 4). Deux formulations demandent une clarification de rédaction en RC-LOT-04, sans rouvrir d'arbitrage :
  - « sans état persistant supplémentaire » (RC-CAND-001) face au fichier d'identité (RC-CAND-005) et à la sauvegarde (RC-CAND-010) ;
  - « toute absence d'identité interrompt » (RC-CAND-005) face au premier déploiement (RC-CAND-010).
- **Quatre garanties V1 ne sont ni conservées ni abandonnées explicitement** par les arbitrages :
  - le préflight de propreté Git ;
  - l'interdiction pour le rôle d'écrire dans les déclarations ;
  - la restriction Debian/Ubuntu ;
  - le journal de déploiement.

  Elles sont inscrites comme questions ouvertes (QO-17 à QO-20), à traiter en RC-LOT-04. L'absence d'arbitrage ne vaut ni suppression ni reconduction automatique. Leur traitement devra respecter le principe directeur de la V2 : une complexité proportionnée aux besoins opérationnels réels.
- **L'état réel du dépôt diffère de ce que décrit `CLAUDE.md`** :
  - le code V1 est complet, alors que `CLAUDE.md` le dit « vide » ;
  - il y a 7 fiches de production, et non 3 ;
  - les adresses des VM proxy de `MIGRATION-NOTES.md` ne correspondent pas aux inventaires.
- **Deux consommateurs de la V1 existent sur le poste en plus de ce dépôt** :
  - un clone opérationnel probable (`repository-controler-lavallee`) qui suit `origin/main` ;
  - un fork pour une autre infrastructure (`repository-controller-gites`).

  Le premier impose que les travaux V2 n'arrivent pas sur `main` tant que Lavallée en dépend (§ 6, PREP-02). Le second illustre l'intérêt de la mutualisation, mais sa migration est **hors du périmètre actuel** (précision du responsable). Il pourra faire l'objet d'une opération indépendante, sans lot dédié.
- **Révision r2 — sept arbitrages préparatoires intégrés** (registre, section distincte) :
  - tag annoté `v1-baseline` sur `7106c66` (PREP-01) ;
  - `main` conserve la V1, branche temporaire `refactor-v2` créée après le commit documentaire de clôture (PREP-02) ;
  - séparation entre référence historique et réalité opérationnelle des adresses (PREP-03, QO-27 résolue méthodologiquement) ;
  - inventaires opérationnels externalisés dans les dépôts d'infrastructure (PREP-03-BIS) ;
  - rapport RC-LOT-01 versionné dans `docs/lots/RC-LOT-01-audit.md` (PREP-04, fichier créé, en attente de commit) ;
  - inventaire des proxies Lavallée reporté en RC-LOT-08 (PREP-05) ;
  - réécriture progressive de `CLAUDE.md` (PREP-06), avec des instructions transitoires au § 9.4. *(r3)* Elles remplaceront intégralement `CLAUDE.md` sur `refactor-v2` (complément validé).
- *(r3)* `refactor-v2` sera créée à partir du commit documentaire de clôture sur `main`, et non à partir de `v1-baseline` (complément validé de PREP-02).
- **Trois corrections rédactionnelles** ont été appliquées au registre (OBS-R1-01 à OBS-R1-03). Elles ne rouvrent aucun arbitrage. La r2 corrige aussi des **dénombrements erronés de la r1** : 4 routes de redirection et non 6, 4 services sur le port 8448 et non 2, 8 fiches simples et non 13 (OBS-12). Ces corrections ont été confirmées par une vérification indépendante (REV-R3-04).
- **Questions techniques (§ 10) :** 30 identifiants, dont **28 ouvertes** (y compris QO-16, partiellement résolue, et QO-30, nouvelle), **1 résolue sur le plan méthodologique** (QO-27) et **1 close** (QO-25). QO-17 à QO-20 restent ouvertes jusqu'à RC-LOT-04.
- **Risques (§ 11) :** 18 risques recensés. 7 sont effectivement acceptés, 7 découlent de choix validés sans que leur acceptation ait été prononcée, et 4 restent à arbitrer.
- **Verdict proposé (r3) : CONSOLIDATION R3 TERMINÉE AVEC RÉSERVES — VALIDATION HUMAINE REQUISE** (§ 14). Aucune réserve n'est bloquante pour la clôture. La validation finale relève du responsable.

---

## 2. État du dépôt

### 2.1 Vérifications effectuées (CONS-01, puis CONS-F01 en r2)

Commandes en lecture seule uniquement : `git branch -a`, `git rev-parse`, `git log`, `git status --porcelain=v1`, `git tag -l`, `git remote -v`, `git ls-files`, `git stash list`, `git worktree list`, `git rev-list --left-right --count main...origin/main`, `git for-each-ref`. Aucun `git fetch` n'a été exécuté : les références distantes sont celles du dernier fetch local.

| Élément | Constat |
| --- | --- |
| Branche courante | `main` (seule branche locale), suit `origin/main` |
| Commit HEAD | `7106c6628cc07da8bb8a5861e6390960d2d23900`, « changed Ip of the lavallee website », 2026-10-07 |
| Références locales (r2) | `refs/heads/main`, `refs/remotes/origin/main`, `refs/remotes/origin/HEAD` : toutes sur `7106c66` |
| Synchronisation | `main` = `origin/main` (0 commit d'avance, 0 de retard, selon les références locales) |
| Working tree (r1) | Propre avant la mission RC-LOT-02 (aucune modification, aucun fichier non suivi) |
| Working tree (début de la r2) | Aucun fichier suivi modifié, rien d'indexé. Trois fichiers non suivis dans `docs/` : les deux livrables r1 et `RC-LOT-01-rapport-audit.md`, déposé par le responsable. Aucune modification inattendue. Répertoire `docs/lots/` absent |
| Working tree (début de la r3) | Aucun fichier suivi modifié, rien d'indexé. Non suivis : les deux livrables r2, dont les empreintes sont identiques à celles de fin de r2, et `docs/lots/RC-LOT-01-audit.md`, également inchangé. La copie source `docs/RC-LOT-01-rapport-audit.md` est **absente**, retirée hors des missions de consolidation (OBS-13). `CLAUDE.md` est identique à HEAD |
| Stash, worktrees | Aucun stash. Un seul worktree |
| Tags | **Aucun** |
| Historique | 15 commits, du 2026-08-02 au 2026-10-07. Aucun commit depuis le 2026-10-07 |
| Fichiers suivis | 58 |
| Distant | `git@github.com:sepp67/repository-controler.git` |

### 2.2 Structure réelle

| Zone | Contenu |
| --- | --- |
| `playbooks/` | `converge-proxy.yml`, `converge-route.yml`, `README.md` |
| `roles/reverse_proxy/tasks/` | `main.yml`, `preflight.yml`, `install.yml`, `registry_load.yml`, `fragment_render.yml`, `candidate_build.yml`, `candidate_validate.yml`, `candidate_apply.yml`, `converge_route.yml`, `deployment_log.yml`, `README.md` |
| `roles/reverse_proxy/{defaults,handlers,meta,templates}/` | `main.yml` (×3), `Caddyfile.j2`, `fragment.caddy.j2`, `README.md` (×4) |
| `schemas/` | `registry-entry.schema.json`, `validate_registry.py`, `README.md` |
| `tests/` | `run_tests.sh` (711 lignes), `check_become.py`, `README.md` |
| `inventories/` | `staging/` et `production/` (`hosts.yml`, `group_vars/proxy.yml`) |
| `registry/` | `staging/` : 9 fiches. `production/` : 7 fiches (`element-web`, `facturier`, `keycloak`, `lavallee-website`, `matrix-bridges`, `matrix-users`, `nextcloud`) |
| CI et outillage | `.github/workflows/ci.yml`, `.yamllint.yml`, `.ansible-lint`, `ansible.cfg` |
| Documentation | `README.md`, `CLAUDE.md`, `docs/04E-…-v0_3.md` (1196 lignes), `docs/06B-…-v0_2.md` (459 lignes), `docs/MIGRATION-NOTES.md` |

Usage réel du modèle V1, compté sur les 16 fiches :

- 20 services publiés, 28 routes ;
- 24 routes `reverse_proxy`, chacune avec **exactement un** backend ;
- 4 routes `redirect` (DAV Nextcloud : 2 par environnement) ;
- 0 service en `frontend_protocol: http` ;
- 4 services sur un port HTTPS spécifique (8448 : `matrix-users` et `matrix-bridges`, en staging et en production) ;
- 2 routes `strip_prefix: true` (facturier `/app/*`, une par environnement) ;
- 12 services sur 20 (8 fiches sur 16 : 3 sur 7 en production, 5 sur 9 en staging) réduits à une route `/` sur 443 vers un seul backend.

*(Dénombrement recalculé en r2 sur les 16 fiches. La r1 indiquait à tort 6 routes de redirection et 2 services sur 8448 : voir OBS-12.)*

### 2.3 Règles actuellement définies dans `CLAUDE.md`

Neuf règles absolues :

1. Le rôle n'écrit jamais dans `registry/`.
2. Deux playbooks publics seulement.
3. Aucun état persistant hors fragments.
4. Un fragment par service.
5. Transport backend en `http` seulement.
6. Identifiants `[a-z0-9-]+`, sans `_`.
7. Debian/Ubuntu seulement.
8. Préflight Git sur `registry/<environment>/`.
9. Jamais de playbook contre la production sans validation séparée.

S'y ajoutent une discipline de travail (ne rien trancher seul, ne rien inventer, suivre l'ordre de 06B), une section « État actuel » et une section « Prochaine étape ». Leur devenir est analysé au § 9.

### 2.4 Différences significatives et constats

| ID | Constat | Portée |
| --- | --- | --- |
| OBS-01 | *(r1)* Le rapport d'audit RC-LOT-01 n'était pas disponible. *(r2)* Le responsable l'a fourni (`docs/RC-LOT-01-rapport-audit.md`, non suivi, 567 lignes). Il est intégré sans réécriture dans `docs/lots/RC-LOT-01-audit.md`, avec des métadonnées de provenance (PREP-04). La correspondance entre l'archive auditée et `7106c66` est très probable mais non prouvée (OBS-14). | Levée côté documentaire. Versionnement par le responsable |
| OBS-02 | La section « État actuel » de `CLAUDE.md` est **obsolète**. Elle décrit `playbooks/`, `roles/`, `schemas/` et `tests/` comme vides : ils sont implémentés depuis `25fedab` (2026-08-03). Elle annonce 3 fiches de production : il y en a 7, avec `facturier`, `lavallee-website`, `nextcloud` et `keycloak` ajoutées les 11 et 18 août. La « Prochaine étape » (EPIC-01) est réalisée. | À corriger lors de la réécriture de CLAUDE.md |
| OBS-03 | Les huit `README.md` de sous-répertoires indiquent « Vide par construction ». `schemas/README.md` mentionne encore 3 fiches de production. | Documentation V1 désynchronisée |
| OBS-04 | `MIGRATION-NOTES.md` donne les VM proxy en `192.168.1.96` (staging) et `192.168.1.95` (production), et cite aussi `.93`. Les inventaires donnent `192.168.1.14` (staging) et `192.168.1.25` (production), modifiés par `2bcf4d8` et `e0afaad`. Le tableau des « placeholders de production non résolus » est dépassé : ces fiches existent désormais avec d'autres adresses. **Je n'ai pas tranché** quelle source fait foi. | Méthode fixée par PREP-03 : `MIGRATION-NOTES.md` n'est pas une source d'adresses opérationnelles (SOT-03). Vérification opérationnelle en RC-LOT-08 (SOT-05, INV-02). Non bloquant (SOT-06) |
| OBS-05 | Le backend de `registry/production/lavallee-website.yml` (`192.168.1.14:8080`, commit `7106c66`) est **la même adresse que l'hôte Ansible du proxy staging** (`inventories/staging/hosts.yml`). Deux explications sont possibles : réaffectation d'adresse après retrait de la VM staging, ou erreur. **Non tranché.** | Donnée historique non corrigée pour la qualification (SOT-02). Vérification opérationnelle en RC-LOT-08 (SOT-05, INV-02). Non bloquant (SOT-06) |
| OBS-06 | Certains commentaires de fiches de production sont restés ceux du staging (exemple : `production/keycloak.yml` mentionne `vm-keycloak-staging` et `192.168.1.76`). | Mineur, à traiter lors de la migration |
| OBS-07 | **Fork V1 pour une autre infrastructure** : `../repository-controler-gites` (distant `sepp67/repository-controller-gites`, 7 commits, divergé de ce dépôt au commit `aa7bed8`, fiche `grav-gites` en staging et en production). Ce consommateur V1 n'est pas cité par la mission. | Hors périmètre actuel, migration indépendante possible (QO-25, close) |
| OBS-08 | **Clone opérationnel probable de Lavallée** : `../repository-controler-lavallee`. *Observations Git locales :* même distant, même HEAD `7106c66`, seules différences : trois changements de mode `755 → 644` sur des scripts, branche suivant `origin/main`. *Réalité opérationnelle :* son usage pour converger les proxies Lavallée est **probable, non démontré**. Aucun journal ni aucune exécution ne l'atteste depuis ce poste. S'il est bien utilisé ainsi, un `git pull` après une fusion V2 sur `main` exposerait Lavallée à la V2. Suivre `main` n'est pas utiliser une « version explicitement identifiée » au sens de GIT-06. | Contraint la stratégie Git (§ 6, PREP-02). À traiter avant la fusion de la V2 dans `main` (QO-16, RA-15) |
| OBS-09 | 04E et 06B **ne sont pas autonomes** malgré leur mention « document autonome ». Plusieurs sections sont « inchangées depuis 04D » ou « reprises par référence » de 04A, 04B, 04D, 06B v0.1 et du gabarit 06A, qui **ne sont pas dans le dépôt**. Le tag V1 ne contiendra donc pas toute la chaîne de spécification V1. *(r3, précisé lors de la finalisation)* **Constat vérifié :** ces documents sont absents du working tree, du commit de référence `7106c66` et des 15 commits accessibles par les références Git locales (`git log --all`, lecture seule). **Non vérifié :** leur existence passée, leur conservation et leur disponibilité dans d'autres sources (autres dépôts, postes, archives, références distantes non rafraîchies). Aucune conclusion n'est tirée sur leur historique. | Réserve sur la complétude de l'archive |
| OBS-10 | Le CLI `gh` n'est pas installé : le statut CI de `7106c66` n'a pas été vérifié. Aucun journal de déploiement (`~/.reverse_proxy_deployment.log`) n'existe sur ce poste : le commit réellement déployé sur les proxies Lavallée n'est pas vérifiable d'ici. | Incertitude consignée dans l'annotation du tag. Elle ne conditionne pas sa création (PREP-01). Statut CI à observer en RC-LOT-03. Commit déployé : INV-07, en RC-LOT-08 (PREP-05) |
| OBS-11 | Aucun secret n'a été détecté dans les fichiers suivis (recherche de `password`, `secret`, `token`, `vault`, `private`, `api_key`). Les inventaires ne contiennent que des adresses privées et un contact ACME. *(r2)* Le rapport RC-LOT-01 ne contient pas non plus de secret, ni d'adresse e-mail. | Information |
| OBS-12 | *(r2)* **Dénombrements erronés dans la r1**, corrigés après recalcul sur les 16 fiches : 4 routes de redirection (et non 6), 4 services sur 8448 (et non 2), 8 fiches et 12 services simples (et non « 13 fiches sur 16 »). Le rapport RC-LOT-01 indique lui aussi « 2 services sur 20 » sur un port autre que 443, ce qui ne correspond pas au dépôt. Son texte historique n'est pas corrigé (DOC-02). | **Confirmée** (REV-R3-04) par une vérification indépendante sur les déclarations YAML de l'archive historique : 16 fiches, 20 services, 24 routes de reverse proxy, 4 redirections, 4 services sur 8448, 12 services simples, 8 fiches simples (3 sur 7 en production, 5 sur 9 en staging) |
| OBS-13 | *(r2)* Le rapport RC-LOT-01 existe désormais en **deux exemplaires** dans le working tree : la copie source non suivie `docs/RC-LOT-01-rapport-audit.md` et la version intégrée `docs/lots/RC-LOT-01-audit.md`. La mission interdit de déplacer ou de supprimer la copie source. *(r3)* Le responsable a confirmé, par comparaison directe des fichiers, que les deux exemplaires sont identiques. Lors du contrôle préalable de la r3, la copie source n'était plus présente dans le working tree. Elle n'a été ni déplacée ni supprimée par Claude. | Identité confirmée. À vérifier de nouveau à l'étape 1 de la procédure (§ 6.3) |
| OBS-14 | *(r2)* **Correspondance entre l'archive RC-LOT-01 et `7106c66`.** Les 13 comptes de lignes du rapport sont identiques à HEAD. L'adresse `192.168.1.14` de `lavallee-website` n'existe qu'à partir de `7106c66` (le parent porte `192.168.1.36`). Les références de lignes contrôlées par sondage correspondent. L'archive n'étant pas disponible et ne contenant pas `.git`, la correspondance reste **probable, non prouvée**. | Incertitude consignée (provenance du rapport, annotation du tag) |

---

## 3. Bilan des arbitrages

| Statut | Nombre | Identifiants |
| --- | --- | --- |
| VALIDÉ | **20** | RP-01, RP-10, RC-CAND-001 à 008, RC-CAND-010 à 019 |
| SANS OBJET | **1** | RC-CAND-009 |
| Total retranscrit (décisions architecturales) | 21 | |
| Arbitrages préparatoires VALIDÉ (section distincte, r2) | **7** | PREP-01, PREP-02, PREP-03, PREP-03-BIS, PREP-04, PREP-05, PREP-06 |

Les arbitrages préparatoires ne sont pas fusionnés avec les décisions architecturales. Ils fixent l'organisation de la transition : Git, sources de données, documentation, gouvernance.

On peut regrouper les arbitrages en cinq blocs :

| Bloc | Arbitrages | Effet principal |
| --- | --- | --- |
| Modèle de données | RP-01, RP-10, RC-CAND-002, 003, 006, 012 | Déclaration minimale, inventaire des backends séparé, HTTPS seul, un backend par route |
| Moteur | RC-CAND-001, 007 | Validation et normalisation en Python, JSON Schema structurel, IR en mémoire |
| Convergence | RC-CAND-004, 010, 016, 017, 018, 019 | Convergence globale seule, Caddyfile unique reconstruit, comparaison, reload, rollback |
| Sûreté de cible et mutualisation | RC-CAND-005, 013, 014 | Moteur générique versionné, plus d'environnements, identité de cible croisée |
| Périmètre et méthode | RC-CAND-008, 011, 015 | Plus de CA interne, qualification sur le Tuxedo, documentation V2 reconstruite |

Points que **les arbitrages ne valident pas** et qui ne doivent pas être présentés comme acquis :

- toute syntaxe YAML (les exemples sont illustratifs) ;
- l'usage de `block` / `rescue` ;
- le nom et l'emplacement du fichier d'identité ;
- le mécanisme de distribution du rôle ;
- l'arborescence documentaire cible, en dehors de l'emplacement `docs/lots/RC-LOT-01-audit.md` fixé par PREP-04 ;
- l'arborescence des dépôts d'infrastructure, les noms de variables, les formats et l'interface de passage des chemins (PREP-03-BIS les renvoie à RC-LOT-04) ;
- l'emplacement et la nature du corpus de référence (QO-30).

*(r3)* Le commit de base de `refactor-v2` est désormais validé : c'est le commit documentaire de clôture sur `main` (complément de PREP-02).

*(r2)* Le nom du tag V1 est désormais validé : `v1-baseline` (PREP-01).

---

## 4. Analyse de cohérence

### 4.1 Convergence globale × reconstruction intégrale × Caddyfile unique (RC-CAND-004, 017, 019, 016)

**COH-01 — Cohérent.** Les quatre décisions se renforcent :

- reconstruire intégralement rend inutile la recopie de l'actif ;
- un fichier unique rend inutiles le nommage, les en-têtes, les orphelins et la bascule de répertoire ;
- sans ciblage, il n'y a plus de cas PRESENT / ABSENT / NOOP.

RC-CAND-016 et RC-CAND-009 en sont des conséquences directes.

- **Risque découlant de choix validés (RA-02, § 11.2, non accepté explicitement) :** une déclaration invalide bloque la convergence globale. Toute convergence reconstruit intégralement le Caddyfile candidat. Caddy n'est rechargé que si la configuration générée diffère de la configuration active et que sa validation a réussi.
- **Question technique :** l'ordre déterministe des blocs et des routes (QO-05, QO-09).

### 4.2 Modèle minimal × inventaire central × normalisation Python (RP-01, RP-10, RC-CAND-001, 002, 003, 007, 012)

**COH-02 — Cohérent.** Le modèle minimal (`domain` + `backend`) n'est possible que grâce à l'inventaire séparé (RP-10) et à des valeurs par défaut appliquées par la normalisation (RC-CAND-001). RC-CAND-012 (référence scalaire) simplifie la résolution. Garder les noms DNS sans les résoudre (RC-CAND-003) est compatible avec une normalisation purement syntaxique : Caddy résout les upstreams à l'exécution.

- **Questions techniques :**
  - forme de l'IR et intégration Python ↔ Ansible (QO-03) ;
  - dépendances Python sur le contrôleur et dans la CI des dépôts d'infrastructure (QO-15, QO-29) ;
  - sort des identifiants V1 (`service_id`, `route_id`, `backend_id`, `project_name`), devenus sans fonction après RC-CAND-004 et RC-CAND-019 (QO-01).
- **Risque découlant d'un choix validé (RA-08, § 11.2) :** une erreur DNS n'est détectée qu'à l'exécution.

### 4.3 Suppression de la CA interne × qualification locale (RC-CAND-011, 015)

**COH-03 — Pas de contradiction. C'est une question de conception réelle.** Les VM temporaires du Tuxedo n'ont pas de domaine public joignable : elles ne peuvent pas obtenir de certificat ACME public. Mais la majorité du périmètre de qualification exigé par RC-CAND-015 (validation déclarative, génération, installation, convergence, idempotence, rollback) **ne dépend pas** de la confiance dans un certificat.

**Orientation de travail du responsable (revue du 2026-12-05, non une spécification)** :

| Niveau | Lieu | Contenu |
| --- | --- | --- |
| N1 — qualification déclarative | Tuxedo et CI | Validation structurelle et sémantique, intégrité des références, normalisation, génération déterministe du Caddyfile |
| N2 — qualification opérationnelle | VM temporaires du Tuxedo | Installation réelle, vérification de l'identité de la cible, convergence, idempotence, `caddy validate`, reload conditionnel, rollback automatique, gestion des erreurs |
| N3 — conditions réelles | Intégration Ranrupt (RC-LOT-07) | DNS public, certificats ACME, fonctionnement HTTPS, redirections HTTP→HTTPS, accessibilité des services publiés |

Cette répartition résout la tension apparente : ce qui exige un domaine public et ACME relève de N3. N1 et N2 couvrent l'intégralité du périmètre exigé par RC-CAND-015.

Contrainte précisée par le responsable : **aucun mécanisme de CA interne ne doit être réintroduit dans Repository Controller** pour les seuls besoins de qualification. Les modalités TLS sur les VM temporaires (N2) restent à spécifier en RC-LOT-04. Une piste à examiner à ce moment-là, sans la présumer : le comportement par défaut de Caddy pour les noms non publics, qui ne demande aucune gestion de CA par le rôle.

- **Question technique :** modalités TLS du niveau N2 (QO-12).
- **Risque découlant de choix validés (RA-09, § 11.2) :** sans qualification ACME réelle sur le Tuxedo, certains défauts liés à l'émission des certificats publics pourraient n'être détectés qu'en RC-LOT-07. Les modalités de qualification TLS restent à définir (QO-12).

### 4.4 Externalisation des configurations × vérification d'identité de la cible (RC-CAND-014, 013, 005)

**COH-04 — Cohérent et complémentaire.** L'externalisation et la suppression des environnements font disparaître la seule protection V1 (`environment` ↔ `environment_name`). Comme la configuration est reconstruite intégralement, une erreur de cible remplacerait la totalité de la configuration d'un proxy. La triple vérification (RC-CAND-005) est la mesure compensatoire adaptée. Les trois sources d'identité se répartissent naturellement :

- l'inventaire Ansible et la configuration de publication vivent dans le dépôt d'infrastructure ;
- l'identité persistante vit sur le proxy.

- *(r2)* PREP-03-BIS confirme cette répartition : inventaires et déclarations dans le dépôt d'infrastructure (EXT-03), chemins transmis au moteur en paramètres (EXT-04), aucune référence codée en dur à une infrastructure (EXT-05).
- **Point de rédaction à clarifier (non contradictoire) :** RC-CAND-001 parle d'IR « sans état persistant supplémentaire », alors que RC-CAND-005 crée un fichier persistant. Ce fichier n'est pas un état **dérivable** (il ne peut pas être reconstruit depuis les déclarations : c'est justement une ancre indépendante). La documentation V2 devra distinguer l'état dérivable (interdit), l'ancre d'identité (exigée) et la sauvegarde (exigée). La règle V1 n° 3 de `CLAUDE.md` est à réécrire en conséquence (§ 9).
- **Question technique :** procédure d'initialisation. « Toute absence interrompt » exclut l'initialisation implicite au premier déploiement, d'où la nécessité d'une procédure distincte (QO-07, QO-10, QO-23).

### 4.5 Propriété exclusive du Caddyfile × migration de Lavallée (RC-CAND-018, 019, 016, RP-01)

**COH-05 — Cohérent. Point d'attention opérationnel fort pour RC-LOT-08.** Trois faits V1 rendent la migration non triviale :

1. **La V1 tolère des fichiers `*.caddy` non gérés** dans `conf.d/`. Ils sont signalés, jamais supprimés (`tasks/main.yml`), et **chargés par Caddy** via l'`import` du fichier principal. Avec un Caddyfile V2 exclusif, ces éventuelles configurations manuelles **cesseraient silencieusement d'être servies**. Un inventaire en lecture seule de `/etc/caddy/` sur les proxies Lavallée actuellement en service est donc un prérequis de la migration (QO-24). *(r2)* Cet inventaire est reporté intégralement en RC-LOT-08 (PREP-05, INV-01 à INV-10).
2. **Le staging Lavallée sert 9 domaines `*.local`** (`*.lavallee.local`, `facturier.local`, `matrix-*.local`) avec `local_certs` et l'endpoint `ca.lavallee.local`. RC-CAND-011 supprime ce mécanisme. La migration du staging Lavallée n'est donc pas une transposition à l'identique (QO-26).
3. **Des résidus V1 restent sur le proxy** (`conf.d/`, `conf.d.previous/`, éventuellement `candidate/`). Ils sont inoffensifs si le Caddyfile V2 ne les importe pas, mais il faut décider de leur sort (QO-24).

Le stockage Caddy (comptes ACME, certificats) reste en place, sans incidence sur le modèle. La convergence de Lavallée vers la V2 suppose aussi l'initialisation de l'identité sur le ou les proxies retenus (QO-07).

**Topologie.** RC-CAND-013 porte exclusivement sur le comportement générique du moteur. La topologie actuelle de Lavallée (deux reverse proxies, staging et production) est un constat. Sa topologie future **n'a pas été arbitrée** et sera déterminée en RC-LOT-08. Les analyses de ce rapport qui mentionnent « les proxies Lavallée » visent l'existant, sans préjuger de cette décision.

### 4.6 Simplicité opérationnelle × rollback automatique (RC-CAND-010)

**COH-06 — Cohérent.** Le Caddyfile unique (RC-CAND-019) réduit le rollback à « restaurer un fichier, puis éventuellement recharger ». C'est plus simple que la bascule de répertoires V1 et compatible avec l'interdiction d'un moteur transactionnel complexe.

Deux points de conception (QO-11) :

- **En V1, le reload est un handler différé en fin de play.** Son échec ne peut pas déclencher de traitement de rattrapage, et l'entrée du journal de déploiement (`changed: true`) est écrite **avant** le reload (DEF-01). Le mécanisme V2 doit obtenir le résultat du reload de manière synchrone.
- Quand le reload échoue, Caddy continue normalement à servir l'ancienne configuration en mémoire. Le rollback rétablirait alors surtout la **cohérence entre le disque et la mémoire**, pour qu'un redémarrage ultérieur ne charge pas le fichier fautif. Que faut-il faire après la restauration (reload ou non) ? À établir en RC-LOT-04.

- **Risque accepté (§ 11.1) :** absence de verrouillage (RA-01).
- **Risque découlant d'un choix validé (RA-11, § 11.2, non accepté explicitement) :** un échec du rollback peut laisser le proxy dans un état qui nécessite une intervention. Le rollback automatique et le signalement explicite de son échec sont exigés par RC-CAND-010. Les modalités de récupération restent ouvertes (QO-11).

### 4.7 Croisements complémentaires

| ID | Croisement | Analyse | Classe |
| --- | --- | --- | --- |
| COH-07 | RC-CAND-006 (HTTPS seul) × RC-CAND-002 (ports HTTPS spécifiques) | Compatibles. Matrix (443 + 8448) reste exprimable. Comportement de la redirection HTTP→HTTPS pour un port non standard, et ports 80/443 nécessaires aux challenges ACME : à préciser. | Question (QO-04) |
| COH-08 | RC-CAND-007 (validation en CI et au déploiement) × RC-CAND-014 (moteur externe) | Le composant de validation doit être consommable par la CI **des dépôts d'infrastructure**, à la version du moteur qu'ils ont choisie. | Question (QO-08, QO-29) |
| COH-09 | RC-CAND-013 (pas d'environnement) × préflight Git V1 | Le chemin `registry/<environment>/` disparaît. Le **principe** « ne converger que des déclarations commitées » n'est ni repris ni abandonné. | Question (QO-17) |
| COH-10 | RC-CAND-004 (suppression des identifiants de ciblage) × RC-CAND-003 (nom unique de backend) | Pas de conflit : le nom de backend est une référence, pas un identifiant de ciblage. | Cohérent |
| COH-11 | RC-CAND-010 (pas de journalisation transactionnelle dédiée) × journal V1 (`deployment_log.yml`) | Le journal V1 est un journal d'audit côté contrôleur, non transactionnel. Il n'est pas visé littéralement, mais son maintien n'est pas décidé. | Question (QO-20) |
| COH-12 | RC-CAND-018 (propriété exclusive) × options globales Caddy | Le contact ACME et les éventuelles options globales doivent provenir des déclarations ou de la configuration de publication. Leur emplacement n'est pas défini. | Question (QO-21) |
| COH-13 | RC-CAND-014 × fork Gîtes (OBS-07) | Le fork illustre l'intérêt de la mutualisation. Sa migration est hors du périmètre actuel (précision du responsable). La roadmap reste limitée à Ranrupt puis Lavallée. | Clarifié (QO-25 close) |

### 4.8 Arbitrages préparatoires × décisions architecturales (r2)

| ID | Croisement | Analyse | Classe |
| --- | --- | --- | --- |
| COH-14 | PREP-01 / PREP-02 × RC-CAND-008 (tag avant la refactorisation) | Cohérent. L'ordre de la procédure (tag sur `7106c66`, puis commit documentaire, puis `refactor-v2`) garantit que le tag précède toute modification V2 et ne contient pas les livrables RC-LOT-01/02 (PREP-01, DOC-06). | Cohérent |
| COH-15 | PREP-02 (commit documentaire avant `refactor-v2`) × GIT-01 (`main` conserve la V1) | Le commit documentaire de clôture sera donc réalisé sur `main`, puis servira de base à `refactor-v2` (complément validé r3). Il n'ajoute que trois documents et ne modifie aucun fichier du moteur : la V1 reste intacte. Un `git pull` du clone Lavallée ne récupérerait que ces documents. | Cohérent. Point d'attention signalé |
| COH-16 | PREP-03 (corpus hors ligne autorisé) × PREP-03-BIS (EXT-02, EXT-05, EXT-06) | Le corpus de référence (PA-03) contiendrait des données réelles de Lavallée (domaines, adresses privées). EXT-02 vise les inventaires opérationnels, EXT-06 les tests opérationnels, et le corpus n'est ni l'un ni l'autre. Sa place dans le dépôt du moteur, ou hors de celui-ci, et sa forme (réelle ou rendue anonyme) ne sont pas tranchées. PREP-03-BIS demande seulement de ne pas confondre corpus et inventaire. | Question (QO-30), à trancher avant la production du corpus |
| COH-17 | PREP-03-BIS × RC-CAND-005 (triple identité) | Cohérent. Deux des trois sources d'identité (inventaire Ansible, configuration de publication) vivent dans le dépôt d'infrastructure (EXT-03). La troisième vit sur le proxy. | Cohérent |
| COH-18 | PREP-05 (inventaire Lavallée en RC-LOT-08) × RC-CAND-018 / QO-13 (migration) | Les spécifications V2 (RC-LOT-04) seront rédigées sans connaître l'état réellement déployé sur Lavallée, notamment d'éventuels fichiers manuels. C'est conforme à SOT-06 (non bloquant). La méthode de migration (QO-13) devra prévoir l'intégration des résultats de l'inventaire en RC-LOT-08. | Cohérent. Risque dérivé (RA-14) |
| COH-19 | PREP-06 × `CLAUDE.md` V1 sur `main` | Pendant RC-LOT-03, `main` porte encore le `CLAUDE.md` V1, et `refactor-v2` porte les instructions transitoires. Un agent travaillant sur `main` appliquerait les règles V1. GIT-02 cantonne les travaux à `refactor-v2`. | Cohérent. Point d'attention signalé |
| COH-20 | GIT-06 (version explicitement identifiée) × clone Lavallée suivant `main` (OBS-08) | L'état actuel n'est pas conforme à GIT-06. PREP-02 impose la vérification des consommateurs avant la fusion. Ce point ne bloque pas RC-LOT-03. | Question (QO-16), risque à arbitrer (RA-15) |
| COH-21 | SOT-01 (`v1-baseline` référence de qualification) × GIT-02 (travaux sur `refactor-v2`) | Cohérent. RC-LOT-03 qualifie le code de `v1-baseline` (par exemple dans un worktree en lecture), et ses livrables sont commités par le responsable sur `refactor-v2`. Le contenu du moteur sur `refactor-v2` est identique à `v1-baseline` jusqu'au début de RC-LOT-05. | Cohérent |
| COH-22 | Corrections OBS-R1-01 / OBS-R1-02 / OBS-R1-03 × décisions RC-CAND-004 / 017 / 011 | Les trois corrections portent sur le champ « Conséquences fonctionnelles », qui est analytique. Les champs « Décision » sont inchangés. OBS-R1-01 retire une obligation Git implicite, ce qui laisse QO-17 entière. OBS-R1-03 ne réintroduit aucune CA interne. | Cohérent |

### 4.9 Classement

| Catégorie | Éléments |
| --- | --- |
| 1. Contradictions architecturales réelles | **Aucune.** Deux points de rédaction à clarifier, sans incidence sur les décisions : persistance (COH-04) et initialisation (COH-04 / QO-07). Aucune contradiction entre les arbitrages préparatoires et les décisions architecturales (COH-14 à COH-22). |
| 2. Risques opérationnels | RA-01 à RA-18 (§ 11), en trois classes : acceptés, découlant de choix validés, à arbitrer |
| 3. Questions de conception technique | 28 ouvertes sur 30 identifiants (§ 10). QO-25 close, QO-27 résolue méthodologiquement |
| 4. Propositions d'amélioration | PA-01 à PA-05 (ci-dessous) |

Propositions d'amélioration (non bloquantes, soumises à validation) :

- **PA-01** — *(r2 : réalisée côté documentaire par PREP-04.)* Le rapport RC-LOT-01 est intégré dans `docs/lots/RC-LOT-01-audit.md`. Le versionnement effectif relève du responsable (DOC-08).
- **PA-02** — Localiser et archiver les documents 04A, 04B, 04D, 06B v0.1 et 06A référencés par 04E/06B (OBS-09), ou consigner explicitement leur absence dans l'annotation du tag `v1-baseline` (proposition d'annotation au § 6.4).
- **PA-03** — Produire en RC-LOT-03, hors ligne et à partir de `v1-baseline`, un **corpus de référence** : la configuration Caddy rendue par la V1 pour les deux registres historiques. Il servira de base aux tests d'équivalence de la migration (QO-13). *(r2)* Cet usage hors ligne est conforme à PREP-03. L'emplacement et la forme du corpus restent à trancher (QO-30).
- **PA-04** — Activer, côté GitHub, une protection du tag `v1-baseline` (renforce GIT-03) et une règle de protection de `main` exigeant une revue avant fusion (renforce GIT-04).
- **PA-05** — Corriger les écarts documentaires OBS-02 à OBS-04 dans le dépôt d'infrastructure Lavallée au moment de l'externalisation, et non dans la V1 archivée (cohérent avec SOT-02).

---

## 5. Matrice d'impact sur le dépôt

Lots : L03 = qualification V1, L04 = spécifications V2, L05 = implémentation, L06 = qualification sur le Tuxedo, L07 = Ranrupt, L08 = Lavallée. « Suppression » s'entend toujours **de la branche V2**, après archivage par le tag V1.

### 5.1 Playbooks

| Chemin | Responsabilité | Arbitrages | Catégorie | Justification | Risques | Lot |
| --- | --- | --- | --- | --- | --- | --- |
| `playbooks/converge-proxy.yml` | Point d'entrée de la convergence complète | 004, 013, 014 | ADAPTER | Seul mode de convergence conservé. Nom, interface et emplacement (dépôt moteur ou dépôt d'infrastructure) à définir | Confusion avec l'interface V1 pendant la transition | L04 (spec), L05 |
| `playbooks/converge-route.yml` | Convergence ciblée | 004 | SUPPRIMER | Supprimé explicitement | Aucun (archivé par le tag) | L05 |
| `playbooks/README.md` | Description | 008 | SUPPRIMER | Obsolète (« vide par construction », deux playbooks) | — | L05 |

### 5.2 Tâches Ansible

| Chemin | Responsabilité | Arbitrages | Catégorie | Justification | Risques | Lot |
| --- | --- | --- | --- | --- | --- | --- |
| `tasks/main.yml` | Orchestration de la convergence complète, détection des orphelins | 004, 010, 016, 017, 019 | ADAPTER (réécriture) | Flux linéaire unique. Détection des orphelins supprimée | Régression de séquencement | L05 |
| `tasks/preflight.yml` | Propreté Git de `registry/<env>/`, capture du SHA | 013, 014 | À ÉTUDIER | Chemin caduc. Principe non arbitré (QO-17) | Perte silencieuse d'une garantie V1 | L04 |
| `tasks/registry_load.yml` | Chargement, assertions, résolution `domain → project_name` | 001, 004, 007 | SUPPRIMER | Remplacé par le composant Python. Résolution de domaine supprimée | Règles V1 utiles non transférées (unicités, exclusivité handler) | L05 |
| `tasks/install.yml` | Garde OS, dépôt APT Caddy, paquet, service, fichier principal | 011, 018, 019 | ADAPTER | Retrait de l'assertion `caddy_tls_mode`. Le dépôt du fichier principal passe dans la convergence. Garde OS selon QO-19 | DEF-02 (pas de reload après changement du fichier principal) | L05 |
| `tasks/fragment_render.yml` | Rendu d'un fragment | 019, 009 | SUPPRIMER | Plus de fragments | — | L05 |
| `tasks/candidate_build.yml` | Copie de l'actif + fragments + retraits | 017, 019 | SUPPRIMER | Copie de l'actif interdite par 017 | — | L05 |
| `tasks/candidate_validate.yml` | `caddy validate` sur le candidat | 010 | ADAPTER | Validation d'un fichier unique. Assertion `caddy_tls_mode` retirée | — | L05 |
| `tasks/candidate_apply.yml` | Comparaison `diff -rq`, bascule de répertoire, notification de reload | 010, 019 | ADAPTER (réécriture) | Comparaison d'un fichier, sauvegarde, reload synchrone, rollback | Rollback mal testé | L05, L06 |
| `tasks/converge_route.yml` | Convergence ciblée (5 cas) | 004 | SUPPRIMER | Supprimé explicitement | — | L05 |
| `tasks/deployment_log.yml` | Journal JSON append-only côté contrôleur | 010, 013 | À ÉTUDIER | Non arbitré (QO-20). Champ `environment` caduc | — | L04 |
| `tasks/README.md` | Description | 008 | SUPPRIMER | Obsolète | — | L05 |
| *(nouveau)* vérification d'identité | Lecture et comparaison des trois identités | 005 | CRÉER | Exigé | Initialisation mal spécifiée | L04, L05 |
| *(nouveau)* génération du Caddyfile unique | Python → IR → Jinja2 | 001, 019 | CRÉER | Exigé | Non-déterminisme | L05 |

### 5.3 Handlers, variables, métadonnées

| Chemin | Responsabilité | Arbitrages | Catégorie | Justification | Risques | Lot |
| --- | --- | --- | --- | --- | --- | --- |
| `handlers/main.yml` | Reload Caddy différé | 010 | À ÉTUDIER | Un handler différé empêche le rollback sur échec du reload (QO-11) | — | L04 |
| `defaults/main.yml` | `caddy_conf_d_dir`, `caddy_candidate_dir`, `registry_path`, `deployment_log_path` | 013, 014, 019, 005 | ADAPTER | Variables de fragments et d'environnement caduques. Ajouter les chemins des déclarations et l'identité | Couplage résiduel au dépôt Lavallée (`playbook_dir/../registry`) | L05 |
| `meta/main.yml` | Plateformes, description, auteur | 013, 014 | ADAPTER | Description « staging, production » et auteur propres à Lavallée. Plateformes selon QO-19. Métadonnées de distribution selon QO-08 | — | L05 |
| `meta/README.md`, `defaults/README.md`, `handlers/README.md` | Description | 008 | SUPPRIMER | Obsolètes | — | L05 |

### 5.4 Templates Jinja2

| Chemin | Responsabilité | Arbitrages | Catégorie | Justification | Risques | Lot |
| --- | --- | --- | --- | --- | --- | --- |
| `templates/Caddyfile.j2` | Fichier principal : options globales, `local_certs`, endpoint CA, `import conf.d` | 011, 018, 019 | ADAPTER (réécriture) | Devient le template du Caddyfile unique. CA et `import` supprimés | — | L05 |
| `templates/fragment.caddy.j2` | Bloc de site par service, en-tête | 019, 006, 012 | SUPPRIMER | Plus de fragments. **Transférer** la logique de rendu des routes (`handle` / `handle_path` / `redir *`) | Perte du correctif `redir *` (`64c2529`) | L05 |
| `templates/README.md` | Description | 008 | SUPPRIMER | Obsolète | — | L05 |

### 5.5 Inventaires et registres

| Chemin | Responsabilité | Arbitrages | Catégorie | Justification | Risques | Lot |
| --- | --- | --- | --- | --- | --- | --- |
| `inventories/staging/*` | Hôte proxy staging, `environment_name`, `caddy_tls_mode: internal`, `staging_ca_endpoint_domain` | 011, 013, 014, PREP-03-BIS | EXTERNALISER | Données Lavallée. Variables CA et environnement caduques. Aucun inventaire opérationnel dans le moteur V2 (EXT-02). Accessible par `v1-baseline` | OBS-04, OBS-05 (vérification en L08, SOT-05) | L05 (retrait de la branche V2), L08 |
| `inventories/production/*` | Hôte proxy production, contact ACME | 013, 014, PREP-03-BIS | EXTERNALISER | Données Lavallée. Le contact ACME reste un besoin (QO-21). EXT-02 | — | L05 (retrait de la branche V2), L08 |
| `registry/staging/*.yml` (9) | Déclarations staging Lavallée | RP-01, RP-10, 011, 014, PREP-03, PREP-03-BIS | EXTERNALISER (+ migration de format) | Modèle V1 remplacé. Domaines `.local` (QO-26) | Perte de services sans équivalent ACME | L08 |
| `registry/production/*.yml` (7) | Déclarations production Lavallée | RP-01, RP-10, 014, PREP-03, PREP-03-BIS | EXTERNALISER (+ migration de format) | Modèle V1 remplacé. Utilisables hors ligne pour le corpus (PREP-03), jamais pour une convergence réelle | Erreur de conversion → PA-03 | L03 (corpus hors ligne), L08 |
| *(nouveau)* inventaire des backends | `nom → host, port` | RP-10, 003, PREP-03-BIS | CRÉER (format dans le moteur, données dans les dépôts d'infrastructure, EXT-03) | Exigé | — | L04, L05, L07, L08 |
| *(nouveau)* configuration Ranrupt | Déclarations, backends, identité | 014 | CRÉER (dans le dépôt Ranrupt, hors de ce dépôt) | Exigé | Valeurs d'infrastructure à fournir par le responsable | L07 |

### 5.6 Schémas, Python, tests, CI, outillage

| Chemin | Responsabilité | Arbitrages | Catégorie | Justification | Risques | Lot |
| --- | --- | --- | --- | --- | --- | --- |
| `schemas/registry-entry.schema.json` | Schéma structurel V1 | RP-01, 006, 012, 007 | SUPPRIMER (remplacé) | Nouveau modèle. JSON Schema conservé comme technique (007) | — | L05 |
| `schemas/validate_registry.py` | Validation JSON Schema en CI, répertoires `staging`/`production` codés en dur | 007, 013 | SUPPRIMER (remplacé) | Remplacé par le composant Python unique | — | L05 |
| `schemas/README.md` | Description | 008 | SUPPRIMER | Obsolète (OBS-03) | — | L05 |
| *(nouveau)* schémas V2 (déclarations, backends) | Validation structurelle | 007, 002, 003 | CRÉER | Exigé | — | L04, L05 |
| *(nouveau)* composant Python | Validation sémantique, références, normalisation, CLI | 001, 007 | CRÉER | Exigé | Dépendances sur le contrôleur (QO-15) | L04, L05 |
| `tests/run_tests.sh` | Suite fonctionnelle V1 (préflight, 5 cas ciblés, orphelins, endpoint CA, journal, idempotence, DAV, Matrix) | 004, 010, 011, 015, 016 | ADAPTER (réécriture) | La majorité des scénarios est caduque. Garder le harnais (binaire Caddy sans root, fixtures Git) et les scénarios encore valables (invalide → échec intégral, idempotence, DAV, Matrix, `strip_prefix`) | Perte de scénarios de non-régression | L05, L06 |
| `tests/check_become.py` | Contrôle statique de `become: true` | — | CONSERVER | Générique, indépendant des arbitrages | — | L05 |
| `tests/README.md` | Description | 008 | SUPPRIMER (remplacé) | Obsolète | — | L05 |
| *(nouveau)* tests unitaires Python et fixtures | Validation et normalisation | 007, 014, PREP-03-BIS | CRÉER | Les données Lavallée quittent le dépôt : il faut des fixtures propres au moteur. Données fictives pour les tests opérationnels (EXT-06) | Statut du corpus réel (QO-30) | L05 |
| *(nouveau)* scénarios de qualification (orientation N1/N2/N3) | N1 déclaratif (CI, Tuxedo). N2 opérationnel : installation, identité, convergence, idempotence, rollback (VM du Tuxedo). N3 conditions réelles (Ranrupt) | 015, 011, PREP-03 | CRÉER | Exigé (015). Répartition N1/N2/N3 : orientation de travail. Données de laboratoire isolées (SOT-04) | QO-12 | L04, L06, L07 (N3) |
| `.github/workflows/ci.yml` | yamllint, schéma, syntax-check ×2, ansible-lint, become, tests | 004, 007, 014 | ADAPTER | Retirer `converge-route.yml` et `yamllint registry/ inventories/`. Ajouter les tests Python | — | L05 |
| `.yamllint.yml` | Règles yamllint | — | CONSERVER | Générique | — | — |
| `.ansible-lint` | Exclusion de `var-naming[no-role-prefix]`, justifiée par 04E § 7.4 | 008, 014 | ADAPTER | Justification caduque. Préfixer les variables d'un rôle mutualisé devient pertinent (à décider en L04) | — | L04, L05 |
| `ansible.cfg` | `roles_path = roles` | 014 | À ÉTUDIER | Dépend du mécanisme de distribution (QO-08) | — | L04 |

### 5.7 Documentation

| Chemin | Responsabilité | Arbitrages | Catégorie | Justification | Risques | Lot |
| --- | --- | --- | --- | --- | --- | --- |
| `docs/04E-…-v0_3.md` | Architecture V1 | 008 | SUPPRIMER (après archivage et transfert, § 7) | Remplacée par les spécifications V2 | Exigences encore valables perdues → table § 7.2 | L04 |
| `docs/06B-…-v0_2.md` | Plan V1 | 008 | SUPPRIMER (après archivage) | Plan réalisé, remplacé | — | L04 |
| `docs/MIGRATION-NOTES.md` | Faits de migration vers Lavallée | 008, 014, PREP-03 | EXTERNALISER (+ archivage) | Faits propres à Lavallée, partiellement périmés (OBS-04). Pas une source d'adresses opérationnelles (SOT-03) | Perte des faits Matrix, DAV, grav-docs | L08 |
| `docs/RC-LOT-02-*.md` | Livrables du présent lot | 008 | CONSERVER | Registre exigé par 008 | — | — |
| `docs/lots/RC-LOT-01-audit.md` | Rapport historique RC-LOT-01 avec provenance | PREP-04 | CRÉÉ (r2), à versionner par le responsable | Non normatif (DOC-04, GOV-09) | Confusion avec une source d'exigences → avertissement en tête | Avant L03 (DOC-05) |
| `docs/RC-LOT-01-rapport-audit.md` (non suivi) | Copie source fournie par le responsable | PREP-04 | Identité avec la version intégrée confirmée par le responsable (OBS-13) | *(r3)* Absente du working tree lors du contrôle préalable de la r3. Ni déplacée ni supprimée par Claude | Commit accidentel d'un doublon s'il réapparaît | Contrôle à l'étape 1 de la procédure (§ 6.3) |
| `README.md` | Guide opérateur V1 | 008, 014 | SUPPRIMER (remplacé) | Nouveau README du moteur | Checklist de production perdue → § 7.2 | L04, L05 |
| `CLAUDE.md` | Règles des agents | 008, PREP-06 | ADAPTER (transition progressive) | Règles V1 en conflit avec les arbitrages (§ 9). V1 conservé sur `main`. Instructions transitoires sur `refactor-v2` en L03, réécriture à l'entrée de L04, finalisation à la clôture de L04 | Un agent appliquant les règles V1 bloquerait RC-LOT-04 | L03 (transitoire), L04 |

---

## 6. Stratégie Git de la transition et procédure de clôture

> Les commandes ci-dessous sont **présentées, pas exécutées**. Aucun commit, aucune branche, aucun tag, aucun fetch ni push n'a été fait (GIT-05, DOC-08). La r1 proposait un tag `v1.0.0` et deux branches (`v1-maintenance`, `v2/refactor`). Ces propositions sont **remplacées** par PREP-01 et PREP-02.

### 6.1 Stratégie validée (PREP-01, PREP-02)

| Élément | Décision | Référence |
| --- | --- | --- |
| Tag historique | `v1-baseline`, annoté, sur `7106c6628cc07da8bb8a5861e6390960d2d23900`, immuable. Ce n'est ni une certification de qualité ni une release sémantique, et il ne contient pas les livrables RC-LOT-01/02 | PREP-01, GIT-03 |
| `main` | Conserve la V1 jusqu'à la qualification de la V2 (après RC-LOT-06) et l'autorisation humaine explicite de fusion | GIT-01, GIT-04 |
| Commit documentaire de clôture RC-LOT-02 | À réaliser par le responsable, sur `main`. Documents uniquement. Non réalisé à la date de la r3 | PREP-02, COH-15 |
| `refactor-v2` | Branche temporaire, créée **à partir du commit documentaire de clôture sur `main`**, et non directement à partir de `v1-baseline`. Le SHA de ce commit est vérifié avant la création (vérification technique, pas un arbitrage). Elle reçoit tous les travaux à partir de RC-LOT-03 : qualification, conception, refactorisation | GIT-02, complément validé r3 |
| Espace de qualification isolé | Espace de travail distinct, positionné sur le contenu historique de `v1-baseline` pour le qualifier sans le modifier. Le moyen technique (par exemple un worktree) est à préciser dans la mission RC-LOT-03 | SOT-01, COH-21, complément validé r3 |
| Maintenance V1 | Aucune branche permanente créée par anticipation | GIT-07 |
| Consommateurs | Utilisent une version explicitement identifiée du moteur. Vérification des consommateurs dépendants de la V1 avant toute fusion dans `main` | GIT-06, QO-16 |
| Opérations Git | Réservées au responsable | GIT-05, GOV-04, DOC-08 |

La création du tag **ne dépend pas** d'une qualification V1 réussie : le tag fige l'état historique, et RC-LOT-03 le qualifie ensuite.

### 6.2 Incertitudes consignées (non résolues)

Ces incertitudes ne bloquent ni le tag ni la clôture. Elles doivent figurer dans l'annotation du tag et ne doivent pas être considérées comme résolues :

| ID | Incertitude | Traitement prévu |
| --- | --- | --- |
| U-01 | Statut CI de `7106c66` non vérifié (`gh` absent, OBS-10) | Observation en RC-LOT-03 (exécution de la CI sur le tag) |
| U-02 | Version du moteur réellement déployée sur les proxies Lavallée inconnue (aucun journal sur le poste) | INV-07, en RC-LOT-08 (PREP-05) |
| U-03 | Documents de spécification amont 04A, 04B, 04D, 06B v0.1 et 06A absents du commit de référence (OBS-09). Un versionnement ailleurs n'est pas exclu | Mention dans l'annotation (PA-02) |
| U-04 | Correspondance entre l'archive auditée par RC-LOT-01 et `7106c66` probable, non prouvée (OBS-14) | Mention dans l'annotation et dans la provenance du rapport |
| U-05 | Écarts documentaires et d'adresses (OBS-02 à OBS-05) | Données historiques non corrigées (SOT-02). Vérification en RC-LOT-08 (SOT-05) |
| U-06 | Références distantes non rafraîchies pendant la mission (aucun `fetch`) | Étape 2 de la procédure |

### 6.3 Procédure ordonnée destinée au responsable

Les « attendu » décrivent l'état constaté le 2026-12-05. Tout écart doit conduire à **suspendre la procédure** et à l'analyser avant de poursuivre.

```bash
# ── Étape 1 — Vérification de l'état du dépôt (lecture seule)
cd ~/Lavallee/repository-controler
git branch --show-current                         # attendu : main
git status --porcelain=v1 --untracked-files=all
#   attendu : uniquement
#     ?? docs/RC-LOT-02-rapport-consolidation.md
#     ?? docs/RC-LOT-02-registre-arbitrages.md
#     ?? docs/lots/RC-LOT-01-audit.md
#   (r3) la copie source docs/RC-LOT-01-rapport-audit.md était absente au début de la r3 ;
#   si elle réapparaît, ne pas l'ajouter au commit (identité confirmée, OBS-13)
git diff --stat; git diff --cached --stat         # attendu : vide (aucun fichier suivi modifié)
git stash list                                    # attendu : vide

# ── Étape 2 — Vérification des références locales et distantes
git fetch origin --prune --tags                   # met à jour les références distantes locales
git rev-parse main origin/main                    # attendu : 7106c6628cc07da8bb8a5861e6390960d2d23900 (×2)
git tag -l                                        # attendu : vide
git ls-remote --tags origin                       # attendu : aucun tag (en particulier pas de v1-baseline)
git ls-remote --heads origin                      # attendu : refs/heads/main seul (pas de refactor-v2)

# ── Étape 3 — Vérification du commit historique de référence
git cat-file -t 7106c6628cc07da8bb8a5861e6390960d2d23900        # attendu : commit
git log -1 --format='%H%n%an <%ae>%n%ad%n%s' 7106c6628cc07da8bb8a5861e6390960d2d23900
git ls-tree -r --name-only 7106c66 | wc -l                       # attendu : 58
git ls-tree -r --name-only 7106c66 docs/                         # attendu : 04E, 06B, MIGRATION-NOTES (aucun RC-LOT-0x)

# ── Étape 4 — Création du tag annoté v1-baseline (message : § 6.4)
git tag -a v1-baseline 7106c6628cc07da8bb8a5861e6390960d2d23900 -F /chemin/vers/annotation-v1-baseline.txt

# ── Étape 5 — Vérification du contenu référencé par le tag
git cat-file -t v1-baseline                       # attendu : tag (annoté, pas léger)
git rev-parse 'v1-baseline^{commit}'              # attendu : 7106c6628cc07da8bb8a5861e6390960d2d23900
git show --no-patch v1-baseline                   # relire l'annotation
git ls-tree -r --name-only v1-baseline | wc -l    # attendu : 58
git ls-tree -r --name-only v1-baseline docs/      # attendu : aucun fichier RC-LOT-0x (PREP-01)
git diff --stat v1-baseline main                  # attendu : vide (avant le commit documentaire)

# ── Étape 6 — Validation humaine des livrables r3 (hors Git)
#   - relire docs/RC-LOT-02-registre-arbitrages.md, docs/RC-LOT-02-rapport-consolidation.md,
#     docs/lots/RC-LOT-01-audit.md ;
#   - contrôler l'intégrité du rapport historique :
tail -n +48 docs/lots/RC-LOT-01-audit.md | sha256sum
#     attendu : 32d297795f320c9c77305be66f929dc14c6e3278e0a3e8d431bee9c56eaeadbb
#   - comparer les empreintes des livrables avec celles du rapport final de mission :
sha256sum docs/RC-LOT-02-registre-arbitrages.md docs/RC-LOT-02-rapport-consolidation.md docs/lots/RC-LOT-01-audit.md

# ── Étape 7 — Commit documentaire de clôture RC-LOT-02 (sur main, PREP-02)
git add docs/RC-LOT-02-registre-arbitrages.md \
        docs/RC-LOT-02-rapport-consolidation.md \
        docs/lots/RC-LOT-01-audit.md
git status --short                                # vérifier : seuls ces 3 fichiers indexés (A)
git diff --cached --stat                          # attendu : 3 fichiers, ajouts uniquement
git commit -m "docs(RC-LOT-02): consolidate architecture decisions and V1 audit"
git diff --stat v1-baseline HEAD                  # attendu : uniquement les 3 documents ajoutés
git rev-parse HEAD                                # noter le SHA du commit documentaire (base de refactor-v2)

# ── Étape 8 — Publication du tag et du commit
git push origin v1-baseline
git push origin main
git ls-remote --tags origin 'v1-baseline*'
#   attendu : refs/tags/v1-baseline (objet tag) et refs/tags/v1-baseline^{} = 7106c66…

# ── Étape 9 — Création de la branche refactor-v2
#   base validée (PREP-02, complément r3) : le commit documentaire de clôture sur main,
#   et non v1-baseline. Vérification technique préalable du SHA :
git rev-parse main origin/main                    # attendu : 2 × le SHA noté à l'étape 7
git switch -c refactor-v2 <SHA-du-commit-documentaire>

# ── Étape 10 — Publication de la branche
git push -u origin refactor-v2

# ── Étape 11 — Vérifications finales
git rev-parse 'v1-baseline^{commit}'              # attendu : 7106c66… (inchangé)
git rev-parse main origin/main refactor-v2 origin/refactor-v2   # attendu : 4 × le commit documentaire
git ls-remote origin                              # attendu : main, refactor-v2, v1-baseline
git diff --stat v1-baseline refactor-v2 -- . ':!docs'           # attendu : vide (moteur V1 inchangé)
git status --short                                # attendu : vide
```

Points d'attention :

- **Copie source RC-LOT-01 (OBS-13)** : le responsable a confirmé son identité avec la version intégrée. Elle était absente au début de la r3. Si elle est présente lors de l'exécution, elle ne doit pas être ajoutée au commit.
- **Ordre du push (étape 8)** : le tag est publié avant `main`, pour que la référence historique existe sur le distant avant tout autre changement.
- **Clone Lavallée** (opérationnel probable, non démontré, OBS-08) : après l'étape 8, un `git pull` dans `../repository-controler-lavallee` récupérerait uniquement les trois documents (COH-15). Ce n'est pas une incompatibilité. La conformité à GIT-06 reste à traiter avant la fusion de la V2 (QO-16).
- **Protection côté GitHub** (facultatif, PA-04) : protéger le tag `v1-baseline` et `main`.

### 6.4 Annotation validée du tag `v1-baseline` (REV-R2-03)

Texte validé par le responsable lors de la revue r2. Il remplace la proposition de la r2 et intègre OBS-R2-07 (documents amont absents *du commit de référence*), OBS-R2-08 (finalités : qualification V1 et référentiel de non-régression) et OBS-R2-09 (versionnement des livrables RC-LOT-01/02 présenté comme une opération distincte). Aucun fichier d'annotation n'a été créé pendant la mission, et le tag n'est pas créé.

```text
Repository Controller — référence historique V1 (v1-baseline)

État historique du moteur avant la refactorisation V2.

Commit de référence :
7106c6628cc07da8bb8a5861e6390960d2d23900

Finalité :
- Préserver le code, les déclarations et la documentation historiques de la V1.
- Constituer la référence de qualification de RC-LOT-03.
- Servir de base à l'établissement du référentiel de non-régression de la V2.

Ce tag ne constitue ni une certification de qualité de la V1, ni une release sémantique.

Ce tag est immuable et ne doit pas être déplacé (PREP-01, GIT-03).

Les livrables documentaires RC-LOT-01 et RC-LOT-02 sont exclus de cette référence historique. Leur versionnement fait l'objet d'un commit documentaire distinct sur main.

Arbitrages architecturaux V2 validés le 2026-12-05.
Référence documentaire : registre RC-LOT-02, PREP-01 et PREP-02.

Incertitudes non résolues à la création du tag :
- Statut CI du commit de référence non vérifié.
- Version du moteur réellement déployée sur les proxies Lavallée inconnue.
- Documents amont 04A, 04B, 04D, 06B v0.1 et 06A absents du commit de référence.
- Correspondance entre l'archive analysée lors de RC-LOT-01 et le commit de référence probable, mais non démontrée.

Écarts historiques connus :
- Section « État actuel » de CLAUDE.md obsolète.
- Divergences entre les adresses des VM proxy documentées dans MIGRATION-NOTES et celles des inventaires.
- Correspondance entre l'adresse déclarée du backend lavallee-website en production et celle du proxy staging.

Ces écarts sont conservés sans correction dans la référence historique, conformément à PREP-03 et SOT-02.

La qualification V1 relève de RC-LOT-03.
La vérification opérationnelle de l'infrastructure Lavallée relève de RC-LOT-08.
```

### 6.5 Retrouver la V1

```bash
git show v1-baseline:docs/04E-proposition-architecture-reverse-proxy-claude-v0_3.md | less
git ls-tree -r --name-only v1-baseline docs/
git worktree add ../repository-controler-v1 v1-baseline        # copie de consultation (HEAD détachée)
git archive --format=tar.gz -o rc-v1-baseline.tar.gz v1-baseline
```

La documentation V2 devra comporter, dans son README ou son registre, une ligne qui renvoie explicitement au tag `v1-baseline`.

### 6.6 Suppression ultérieure des documents historiques (RC-LOT-04, branche V2 uniquement)

Cette étape est hors du périmètre de RC-LOT-02. Elle est rappelée pour mémoire (RC-CAND-008) :

```bash
git cat-file -e v1-baseline:docs/04E-proposition-architecture-reverse-proxy-claude-v0_3.md && echo archivé
git rm docs/04E-proposition-architecture-reverse-proxy-claude-v0_3.md docs/06B-plan-developpement-deepseek-v0_2.md   # sur refactor-v2
```

---

## 7. Inventaire documentaire

### 7.1 Actions proposées par document

| Document | Contenu | Action proposée | Moment | Remarque |
| --- | --- | --- | --- | --- |
| `docs/04E-…-v0_3.md` | Architecture V1 complète | **Archiver dans Git puis supprimer de la branche V2** | Fin de RC-LOT-04, après validation des spécifications V2 et transfert des éléments de § 7.2 | Sert encore de référence V1 pendant RC-LOT-03 |
| `docs/06B-…-v0_2.md` | Plan EPIC-01 à 12 (V1) | **Archiver puis supprimer** | Début de RC-LOT-04 | Entièrement réalisé ou caduc. La méthode « contrôle des ajouts arbitraires » est transférée dans CLAUDE.md |
| `docs/MIGRATION-NOTES.md` | Faits de migration Lavallée, VM, placeholders | **Archiver puis supprimer**. Faits Lavallée **fusionnés** dans le dépôt d'infrastructure Lavallée | RC-LOT-08 (suppression au plus tôt en RC-LOT-04 si le transfert est garanti) | Pas une source d'adresses opérationnelles (SOT-03). Corriger OBS-04 lors du transfert, après vérification (SOT-05) |
| `docs/RC-LOT-02-registre-arbitrages.md` | Registre des arbitrages V2 | **Conserver**, puis actualiser à chaque nouvel arbitrage | — | Premier document normatif V2 |
| `docs/RC-LOT-02-rapport-consolidation.md` | Ce rapport | **Conserver** comme trace du lot | — | Non normatif |
| `README.md` | Guide opérateur V1 | **Remplacer** par un nouveau README du moteur | RC-LOT-04 (structure), RC-LOT-05 (contenu) | Checklist de production : voir § 7.2 |
| `CLAUDE.md` | Règles agents V1 | **Transition progressive** (PREP-06) | V1 conservé sur `main`. Instructions transitoires sur `refactor-v2` en RC-LOT-03, réécriture à l'entrée de RC-LOT-04, finalisation à sa clôture (§ 9.3) | Non modifié par la présente mission |
| `playbooks/README.md`, `schemas/README.md`, `roles/reverse_proxy/{defaults,handlers,meta,tasks,templates}/README.md` | « Vide par construction » | **Archiver puis supprimer** | RC-LOT-05 | Obsolètes (OBS-03) |
| `tests/README.md` | Description de la suite V1 | **Remplacer** | RC-LOT-05 | |
| Commentaires de code citant « 04E § x » | Traçabilité V1 | Disparaissent avec la réécriture | RC-LOT-05 | Références orphelines si 04E est supprimé avant la réécriture du code |
| `.ansible-lint` (commentaire) | Justification fondée sur 04E § 7.4 | **Actualiser** | RC-LOT-05 | |
| `docs/lots/RC-LOT-01-audit.md` | Rapport d'audit RC-LOT-01 avec provenance | **Conserver** comme trace historique **non normative** (PREP-04) | Créé en r2, versionné par le responsable avant RC-LOT-03 (DOC-05) | Texte historique intact (DOC-02) |
| `docs/RC-LOT-01-rapport-audit.md` (non suivi) | Copie source du rapport | Identité confirmée par le responsable (OBS-13). *(r3)* Absente du working tree au début de la r3 | — | Ne pas l'ajouter au commit si elle est présente |

### 7.2 Informations encore pertinentes à transférer avant toute suppression

| Information | Source V1 | Toujours applicable ? | Destination proposée |
| --- | --- | --- | --- |
| Exclusions de périmètre : déploiement applicatif, VM/Proxmox, DNS public, pare-feu, WireGuard, health checks, secrets applicatifs | 04E § 2, § 3.2 | Oui (concorde avec mission § 5) | Spécifications fonctionnelles V2 |
| Le rôle n'écrit jamais dans les déclarations | 04E § 7.2, § 9.4. CLAUDE.md règle 1 | Non arbitré, ni supprimé ni reconduit (QO-18) | Spécifications fonctionnelles V2 et CLAUDE.md |
| Transport backend exclusivement HTTP, pas de champ `protocol` | 04E § 6.7, § 10.5 | Oui (RC-CAND-006) | Spécifications techniques V2 |
| Domaine = FQDN complet, sans composition implicite | 04E § 6.10 | Probable, à reconfirmer en RC-LOT-04 | Spécifications techniques V2 |
| Champs inconnus rejetés (`additionalProperties: false`) | 04E § 6.13 | Probable | Spécifications techniques V2 |
| Une déclaration invalide fait échouer toute la convergence, sans application partielle | 04E § 6.13, § 9.2 | Oui (implicite dans 004 et 017) | Spécifications fonctionnelles V2 |
| Une configuration invalide ne remplace jamais une configuration active valide | 04E § 14 | Oui (010) | Spécifications techniques V2 |
| Reload gracieux (`reload`, jamais `restart`) | 04E § 8.6 | Oui (010, « reload conditionnel ») | Spécifications techniques V2 |
| Unicité du couple `(domaine, port)`. Fusion en un seul bloc de site | 04E § 6.11, § 15 | Oui (adresses de site dupliquées invalides pour Caddy) | Spécifications techniques V2 |
| Matrix : même port backend pour le client et la fédération, ports d'écoute 443 et 8448 différents | MIGRATION-NOTES | Oui | Fixture de test + dépôt Lavallée |
| Redirections DAV : `redir *` obligatoire quand la cible commence par `/` | `fragment.caddy.j2`, commit `64c2529` | Oui | Spécifications techniques V2 + test de non-régression |
| `strip_prefix` → `handle_path`. Route `/` → `handle` sans matcher | `fragment.caddy.j2` | Oui (002 : suppression de préfixe) | Spécifications techniques V2 |
| `caddy validate --adapter caddyfile` obligatoire sur un fichier temporaire sans extension | `tests/run_tests.sh` (commentaire) | Oui | Spécifications techniques V2 |
| `become: true` obligatoire sur les écritures VM + contrôle statique | `tests/check_become.py` | Oui | Plan de qualification |
| `roles_path` nécessaire pour résoudre le rôle depuis la racine | `tests/run_tests.sh` (commentaire) | Selon QO-08 | Spécifications techniques V2 |
| Idempotence rompue par des horodatages dans le contenu comparé | `candidate_apply.yml` (commentaire) | Oui (QO-09) | Spécifications techniques V2 |
| Installation de Caddy depuis le dépôt APT officiel (absent des dépôts Debian standard) | `install.yml` | Oui, probablement | Spécifications techniques V2 |
| Debian/Ubuntu exclusivement. AppArmor à vérifier | 04E § 3.1, HYP-006 | Non arbitré, ni supprimé ni reconduit (QO-19) | Spécifications techniques V2 |
| Sauvegarde du stockage Caddy (comptes ACME) hors périmètre du rôle, mais prérequis opérationnel | 04E § 10.4. README § Sauvegarde | Oui (sans la partie CA interne) | Spécifications fonctionnelles V2 (dépendances externes) |
| Garde humaine séparée avant toute convergence en production | CLAUDE.md règle 9. README checklist | Oui, transposée aux dépôts d'infrastructure. Principe de gouvernance repris par GOV-06 | CLAUDE.md des dépôts d'infrastructure + spécifications V2 |
| `grav-docs` : staging uniquement. `webcam` : absent en production | MIGRATION-NOTES | Oui (données Lavallée) | Dépôt d'infrastructure Lavallée |
| Méthode : ne rien trancher seul, ne rien inventer, signaler les écarts | CLAUDE.md « Discipline » | Oui | CLAUDE.md V2 |

Aucune exigence encore applicable n'a été identifiée **en dehors** de cette table. Les éléments V1 suivants sont volontairement **non transférés**, car rendus caducs par un arbitrage : endpoint `root.crt`, RISK-006 et RISK-010, cinq cas de convergence ciblée, nommage et en-tête de fragment, détection des orphelins, `environment_name`, `caddy_tls_mode`, bascule de répertoire et HYP-001 (rename atomique de répertoire).

---

## 8. Proposition d'arborescence documentaire V2

Proposition concise, soumise à validation (les noms de fichiers ne sont pas décidés) :

```text
README.md                         # présentation du moteur, usage, lien vers le tag V1
CLAUDE.md                         # règles V2 des agents (réécrit à l'entrée de RC-LOT-04)
docs/
├── 00-registre-arbitrages.md     # ← docs/RC-LOT-02-registre-arbitrages.md, enrichi au fil des lots
├── 10-specifications-fonctionnelles.md   # RC-LOT-04
├── 20-specifications-techniques.md       # RC-LOT-04 (modèle, backends, IR, Caddyfile, identité, rollback)
├── 30-plan-implementation.md             # RC-LOT-04, exécuté en RC-LOT-05
├── 40-plan-qualification.md              # RC-LOT-04 ; N1/N2 exécutés en RC-LOT-06 (CI + Tuxedo), N3 en RC-LOT-07
└── lots/
    ├── RC-LOT-01-audit.md                # créé en r2 (PREP-04), non normatif
    ├── RC-LOT-02-rapport-consolidation.md
    └── RC-LOT-03-qualification-v1.md     # livrable RC-LOT-03
```

Principes :

- un seul document par niveau (fonctionnel, technique, plan) ;
- les rapports de lot sont non normatifs et rangés à part ;
- les données d'infrastructure n'ont **aucune place** dans ce dépôt (RC-CAND-014, EXT-02, EXT-05). Le statut d'un éventuel corpus de non-régression issu des déclarations historiques relève de QO-30 ;
- les guides d'intégration propres à Ranrupt et à Lavallée vivent dans leurs dépôts respectifs.

Renommer ou déplacer les livrables RC-LOT-02 ne fait pas partie de la présente mission.

---

## 9. Règles de `CLAUDE.md` à actualiser

### 9.1 Analyse règle par règle

| Élément de CLAUDE.md | État au regard des arbitrages | Action proposée lors de la réécriture |
| --- | --- | --- |
| « Documents de référence — autorité absolue » (04E, 06B, MIGRATION-NOTES) | **En conflit** avec RC-CAND-008 et l'ensemble des arbitrages | Remplacer par le registre des arbitrages et les spécifications V2. Mentionner le tag V1 comme archive |
| Règle 1 — pas d'écriture dans `registry/` | Non traitée explicitement : ni supprimée ni reconduite | Selon QO-18 |
| Règle 2 — deux playbooks publics | **Caduque** (RC-CAND-004) | Remplacer selon QO-23 |
| Règle 3 — aucun état persistant hors fragments | **Caduque dans sa forme** (005, 010, 019) | Reformuler : pas d'état dérivable persistant. Identité et sauvegarde autorisées |
| Règle 4 — un fragment par service | **Caduque** (019, 009) | Remplacer par « Caddyfile unique, un bloc par adresse de site » (à confirmer en RC-LOT-04) |
| Règle 5 — transport backend en `http` seulement | **Maintenue** (006) | Conserver |
| Règle 6 — `[a-z0-9-]+`, `_` interdit | Justification caduque (009) | Réécrire selon le contrat V2 (QO-01, QO-02) |
| Règle 7 — Debian/Ubuntu seulement | Non traitée : ni supprimée ni reconduite | Selon QO-19 |
| Règle 8 — préflight Git de `registry/<environment>/` | Chemin caduc (013, 014). Principe non traité | Selon QO-17 |
| Règle 9 — pas de playbook contre la production | À transposer (013, 014) | Règle générique : aucune convergence contre une infrastructure réelle sans validation humaine séparée. Inventaires réels hors du dépôt moteur |
| Discipline — ne rien trancher seul, ne rien inventer | Toujours pertinente | Conserver. Références → registre et spécifications V2 |
| Discipline — « Suis l'ordre des Epics de 06B » | **Caduque** | Remplacer par la roadmap RC-LOT et le plan V2 |
| « État actuel du dépôt » | **Obsolète** (OBS-02) | Réécrire |
| « Prochaine étape suggérée » (EPIC-01) | **Obsolète** | Réécrire |

### 9.2 Conflits avec la présente mission

- **Aucun conflit n'a suspendu d'action.** La création des deux livrables n'est interdite par aucune règle de `CLAUDE.md`.
- **Tension signalée :** `CLAUDE.md` désigne 04E comme « seule source de vérité » et interdit d'en dévier « sans validation humaine explicite ». Les arbitrages de la mission **sont** cette validation humaine explicite (validés par le responsable le 2026-12-05). Ce rapport et le registre les traitent donc comme la référence V2, sans modifier 04E ni 06B. Toute proposition de modification de ces documents est signalée ici, comme `CLAUDE.md` l'exige, et non appliquée.
- **Conséquence pour la suite :** tant que `CLAUDE.md` n'est pas réécrit, un agent qui l'appliquerait strictement **refuserait** de produire des spécifications V2 contraires à 04E. Sa réécriture est donc une condition d'entrée de RC-LOT-04 (PREP-06, étape 3). Pour RC-LOT-03, des **instructions transitoires** encadrent la qualification de la V1 sur `refactor-v2` (§ 9.4).

### 9.3 Calendrier validé (PREP-06, complété en r3 — OBS-R2-11, option B)

| Étape | Branche | Action |
| --- | --- | --- |
| RC-LOT-02 | `main` | Conservation du `CLAUDE.md` V1 sans modification |
| Ouverture de RC-LOT-03 | `refactor-v2` | **Remplacement intégral** par les instructions transitoires validées (§ 9.4) |
| Entrée de RC-LOT-04 | `refactor-v2` | Réécriture pour encadrer la conception V2 (structure cible en 8 sections, GOV-01 à GOV-11) |
| Clôture de RC-LOT-04 | `refactor-v2` | Finalisation à partir des spécifications V2 validées |

Le remplacement intégral est un complément validé de PREP-06 (registre, champ « Complément validé (r3) »). Le `CLAUDE.md` historique reste accessible depuis le tag `v1-baseline` et depuis `main` pendant la transition. Son remplacement effectif n'est pas autorisé pendant RC-LOT-02.

Le futur `CLAUDE.md` définit la gouvernance du travail assisté par IA. Il référence les spécifications sans les dupliquer (GOV-11). Les règles techniques non arbitrées, notamment QO-17 à QO-20, n'y figurent pas comme exigences V2. Les actions proposées au § 9.1 seront appliquées aux étapes « Entrée » et « Clôture » de RC-LOT-04, selon les décisions prises sur les questions correspondantes.

### 9.4 Instructions transitoires pour RC-LOT-03 (CONS-F08, corrigées en r3)

Texte validé par le responsable (REV-R2-04), sous réserve des observations OBS-R2-10 à OBS-R2-13 intégrées en r3. Il **remplacera intégralement** `CLAUDE.md` sur `refactor-v2` à l'ouverture de RC-LOT-03 (§ 9.3). Il suit la structure cible de PREP-06, en huit sections, pour préparer la réécriture de RC-LOT-04. Sa validation finale relève du responsable.

```markdown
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
```

---

## 10. Questions techniques

Statuts : **Ouverte** · **Partiellement résolue** (une partie tranchée par un arbitrage, le reste ouvert) · **Résolue (méthodologie)** · **Close**. Les identifiants historiques ne sont pas renumérotés. Les lots : L03 à L08 = RC-LOT-03 à RC-LOT-08.

| ID | Question | Statut | Lot responsable | Décisions associées | Prérequis | Justification du statut |
| --- | --- | --- | --- | --- | --- | --- |
| QO-01 | Contrat exact du modèle déclaratif : syntaxe des extensions, unité de fichier, identifiants conservés, forme de la référence de backend permettant une évolution vers plusieurs backends | Ouverte | L04 | RP-01, 002, 004, 012 | — | 002 renvoie explicitement à RC-LOT-04. Les exemples sont illustratifs |
| QO-02 | Contrat exact de l'inventaire des backends : format, règles de validation de `host` (IPv4, DNS, IPv6 ?) et de `port`, unicité, backends non référencés, place dans l'arborescence du dépôt d'infrastructure | Ouverte | L04 | RP-10, 003, PREP-03-BIS | — | 003 renvoie la validation à RC-LOT-04. PREP-03-BIS fixe le principe (dépôts d'infrastructure, EXT-03), pas le format |
| QO-03 | Représentation interne normalisée et intégration Python ↔ Ansible (filtre, module, lookup, script), lieu d'exécution | Ouverte | L04 | 001, 007 | — | 001 fixe la répartition, pas l'interface |
| QO-04 | Ports HTTPS multiples : plusieurs ports par domaine, redirection HTTP→HTTPS sur un port non standard, ports 80/443 requis pour ACME | Ouverte | L04 | 002, 006 | — | 002 et 006 exigent la capacité, pas le comportement |
| QO-05 | Priorité des routes et redirections : ordre déclaré, ou tri des `handle` par spécificité dans l'adaptateur Caddyfile ? | Ouverte | L03 (observation), L04 (décision) | 002, 019 | Observation V1 (DEF-05) | Hypothèse non confirmée, déjà relevée par RC-LOT-01 (§ 5) |
| QO-06 | Représentation de la route par défaut (`/`, implicite ou explicite) et comportement d'un domaine sans route `/` | Ouverte | L04 | 002 | — | Conséquence de la déclaration minimale |
| QO-07 | Identité persistante : noms des variables, format, emplacement, droits, procédure d'initialisation (y compris sur un proxy déjà en service, cas de Lavallée selon la topologie retenue en RC-LOT-08), procédure de changement délibéré | Ouverte | L04 (L08 pour Lavallée) | 005, PREP-03-BIS | — | 005 renvoie explicitement ces points |
| QO-08 | Conditionnement et distribution du rôle, arborescence du moteur, contrat moteur ↔ dépôt d'infrastructure : passage des chemins en paramètres (EXT-04), gestion séparée des secrets et des surcharges locales (EXT-08), identification de version (GIT-06) | Ouverte | L04 | 014, PREP-02, PREP-03-BIS | — | 014 et PREP-03-BIS renvoient explicitement à RC-LOT-04 |
| QO-09 | Génération déterministe : ordre des blocs et des routes, normalisation des espaces, en-tête sans horodatage ni SHA dans le contenu comparé, paramètres d'entrée nécessaires à la génération (OBS-R1-02) | Ouverte | L04 | 010, 017, 019 | — | Exigée par 010 et 017, non spécifiée |
| QO-10 | Premier déploiement sans configuration précédente : pas de sauvegarde, Caddyfile du paquet présent, identité absente | Ouverte | L04 | 010, 005 | — | 010 le déclare « à spécifier » |
| QO-11 | Modalités du rollback : obtention synchrone du résultat du reload, restauration, reload après restauration, échec du rollback, emplacement et rétention de la sauvegarde, usage ou non de `block`/`rescue` | Ouverte | L04 | 010 | Observation V1 (DEF-01) | 010 déclare ces points « à spécifier » |
| QO-12 | Qualification sans CA interne : modalités TLS du niveau N2 sur des VM non exposées, moyen de provoquer un échec du reload. Base : orientation N1/N2/N3 (§ 4.3). Contrainte : aucune CA interne réintroduite | Ouverte | L04 (stratégie), L06 (N1/N2), L07 (N3) | 011, 015 | — | L'orientation fixe la répartition, pas les modalités TLS de N2 |
| QO-13 | Migration des déclarations historiques : outil ou conversion manuelle, critère d'équivalence (corpus, PA-03), coexistence transitoire, intégration des résultats de l'inventaire RC-LOT-08 | Ouverte | L04 (méthode), L08 (exécution) | RP-01, PREP-03, PREP-05 | Corpus (QO-30), inventaire INV-01 à INV-10 | RP-01 impose une « opération contrôlée » sans la définir |
| QO-14 | Traitement d'un registre vide : échec, ou Caddyfile minimal valide ? | Ouverte | L04 | 017, 019 | Observation V1 (DEF-03) | Non traité par les arbitrages |
| QO-15 | Versionnement des dépendances : `ansible-core`, Python, `jsonschema`, `PyYAML`, version de Caddy (non épinglée en V1) | Ouverte | L04 | 001, 007, 014 | — | 014 implique une reproductibilité par version du moteur. RT-10 de RC-LOT-01 |
| QO-16 | Protection des consommateurs V1 avant la fusion de la V2 dans `main` : conformité à GIT-06 du clone Lavallée, opérationnel probable mais non démontré (OBS-08), modalités de vérification des dépendances Git, interdiction de convergence V2 vers Lavallée avant RC-LOT-08 | **Partiellement résolue** | Avant la fusion (après L06), L08 | 008, 014, PREP-02 | RC-LOT-06 terminé | PREP-02 tranche la stratégie de branches (GIT-01 à GIT-07). Reste la vérification des consommateurs, exigée par PREP-02 avant fusion et distincte de l'inventaire PREP-05 |
| QO-17 | Sort du préflight de propreté Git, et plus largement des éventuelles conditions de versionnement des déclarations fournies au moteur (OBS-R1-01) : maintien, adaptation ou abandon ? | Ouverte | L04 | 004, 007, 013, 014 | — | Règle V1 non arbitrée : ni supprimée ni reconduite |
| QO-18 | Sort de la règle « le moteur n'écrit jamais dans les déclarations » : maintien, adaptation ou abandon ? | Ouverte | L04 | 018 | — | Règle V1 non arbitrée explicitement |
| QO-19 | Sort de la restriction Debian/Ubuntu et de la garde OS : maintien, adaptation ou abandon ? | Ouverte | L04 | — | — | Règle V1 non arbitrée |
| QO-20 | Sort du journal de déploiement côté contrôleur (audit, non transactionnel) : maintien, adaptation ou abandon ? | Ouverte | L04 | 010 | Observation V1 (DEF-13) | Règle V1 non arbitrée. Proximité avec l'exclusion de 010 |
| QO-21 | Emplacement des options globales Caddy (contact ACME notamment) dans le nouveau modèle | Ouverte | L04 | 011, 018 | — | Conséquence de 011, 013 et 018 |
| QO-22 | Chemin du Caddyfile géré, propriétaire, mode, mention « généré » | Ouverte | L04 | 018, 019 | — | Conséquence de 018 et 019 |
| QO-23 | Interface publique : nombre et noms des points d'entrée (convergence, installation, initialisation d'identité), emplacement des playbooks (moteur ou infrastructure) | Ouverte | L04 | 004, 005, 014, PREP-03-BIS | — | 004 supprime `converge-route.yml` sans définir l'interface cible |
| QO-24 | Fichiers V1 sur les proxies Lavallée : résidus (`conf.d/`, `conf.d.previous/`, `candidate/`) et éventuels `*.caddy` manuels tolérés par la V1 | Ouverte | **L08** (r1 : L03) | 016, 018, PREP-05 | Autorisation humaine distincte (lecture seule). INV-04, INV-05, INV-09 | Inventaire reporté intégralement en RC-LOT-08 par PREP-05 |
| QO-25 | ~~Statut du fork `repository-controller-gites`~~ | **Close** | — | 014 | — | Revue r1 : migration hors du périmètre actuel, opération indépendante possible, aucun lot créé ni modifié |
| QO-26 | Domaines staging Lavallée en `.local` après suppression de la CA interne : renommage en sous-domaines publics, retrait, autre ? | Ouverte | L08 (préparation en L04) | 011, 013 | — | Conséquence de 011, non arbitrée pour Lavallée |
| QO-27 | Source de vérité des adresses Lavallée (OBS-04, OBS-05) | **Résolue (méthodologie)** | — (vérification opérationnelle en L08) | PREP-03 | — | SOT-01 à SOT-06 fixent la méthode. OBS-04 et OBS-05 restent ouvertes sur le plan opérationnel jusqu'à RC-LOT-08 (SOT-05, INV-02). Aucune divergence n'est résolue par anticipation |
| QO-28 | Prérequis réseau de Ranrupt pour ACME : acheminement de 80/443 depuis le VPS OVH par WireGuard vers le proxy | Ouverte | L07 | 006, 011 | — | Hors périmètre du rôle, mais conditionne l'émission des certificats (N3) |
| QO-29 | Stratégie CI : CI du moteur (fixtures fictives, tests unitaires, syntaxe) et CI des dépôts d'infrastructure (validation des déclarations avec la version du moteur choisie) | Ouverte | L04 | 007, 014, PREP-03-BIS | — | Conséquence de 007, 014 et EXT-06 |
| QO-30 | *(nouvelle, r2)* Emplacement et nature du corpus de référence V1 (PA-03) : dans le dépôt du moteur (`refactor-v2`) ou hors de celui-ci, données réelles de Lavallée ou rendues anonymes, durée de conservation, articulation avec EXT-02, EXT-05 et EXT-06 | Ouverte | Avant la production du corpus en L03. L04 pour son usage dans les tests V2 | PREP-03, PREP-03-BIS, 014 | — | COH-16 : les arbitrages autorisent l'usage hors ligne sans fixer l'emplacement ni la forme |

**Compteurs (recalculés sur le tableau ci-dessus) :** 30 identifiants. **28 ouvertes**, dont 1 partiellement résolue (QO-16) et 1 nouvelle (QO-30). **1 résolue sur le plan méthodologique** (QO-27). **1 close** (QO-25).

QO-17 à QO-20 portent sur des règles V1 que les arbitrages ne couvrent pas. Leur absence d'arbitrage ne vaut ni suppression ni reconduction. Elles seront traitées en RC-LOT-04, selon le principe d'une complexité proportionnée aux besoins opérationnels réels. Ce rapport ne prend aucune décision à leur sujet. Les questions de syntaxe, d'interface, de dépendances, de validation, de rollback et de tests restent ouvertes, faute de décision humaine explicite.

Répartition par lot principal :

| Lot | Questions |
| --- | --- |
| Avant RC-LOT-03 | Aucune (QO-27 résolue méthodologiquement) |
| RC-LOT-03 | QO-05 (observation), QO-30 (avant la production du corpus). Observations utiles à QO-11, QO-14, QO-20 |
| RC-LOT-04 | QO-01 à QO-04, QO-06 à QO-15, QO-17 à QO-23, QO-29, QO-30 (usage dans les tests V2) |
| RC-LOT-06 | QO-12 (exécution N1/N2) |
| RC-LOT-07 | QO-12 (N3), QO-28 |
| Avant la fusion de la V2 dans `main` (après RC-LOT-06) | QO-16 |
| RC-LOT-08 | QO-07 (Lavallée), QO-13 (exécution), QO-24, QO-26. Vérification opérationnelle d'OBS-04 et d'OBS-05 (SOT-05) |

---

## 11. Risques opérationnels

Trois classes sont distinguées. Seule la première correspond à des risques **effectivement acceptés** par un texte validé. Les deux autres ne doivent pas être présentées comme acceptées. *(r3)* Le responsable a validé ce classement (REV-R2-02). Cette validation ne vaut pas acceptation implicite des onze risques des classes 11.2 et 11.3. Les mesures indiquées dans ces deux classes sont des pistes, pas des exigences validées.

### 11.1 Risques effectivement acceptés (le texte d'un arbitrage les assume)

| ID | Risque | Origine (texte validé) | Mesure prévue |
| --- | --- | --- | --- |
| RA-01 | Deux convergences simultanées sur un même proxy peuvent se corrompre mutuellement | RC-CAND-010 : pas de verrouillage, « ne pas lancer simultanément plusieurs convergences » | Discipline : jamais de convergences concurrentes |
| RA-04 | Une configuration valide peut router vers un backend en panne, sans détection | RC-CAND-010 : pas de vérifications approfondies des applications | Les contrôles approfondis de disponibilité des applications sont hors du périmètre du moteur. Une éventuelle supervision externe relève d'un dispositif indépendant *(OBS-R2-01)* |
| RA-05 | Pas de répartition de charge ni de haute disponibilité | RC-CAND-012 : hors périmètre | Évolution ultérieure possible |
| RA-06 | Le trafic entre Caddy et les backends circule en HTTP, non chiffré | RC-CAND-006 : transport HTTP maintenu (choix architectural du moteur) | Le moteur ne chiffre pas ce trafic, et c'est un choix architectural assumé. Sa protection éventuelle relève des mesures de sécurité réseau propres à chaque infrastructure, hors du moteur. L'appartenance à un réseau interne n'est pas présentée comme une garantie suffisante de confidentialité. Aucune exigence nouvelle de chiffrement, de segmentation ou de filtrage n'est introduite *(OBS-R2-02)* |
| RA-07 | Un service ne peut pas être publié en HTTP simple | RC-CAND-006 : publication HTTP hors périmètre | — |
| RA-12 | *(r2)* La référence `v1-baseline` est créée sans CI vérifiée ni qualification préalable : elle peut figer un état défectueux | PREP-01 : « ne constitue pas une certification de qualité » | Qualification en RC-LOT-03, à partir du tag. Incertitudes dans l'annotation (§ 6.4) |
| RA-13 | *(r2)* Des divergences d'adresses Lavallée non résolues subsistent pendant le développement de la V2 et l'intégration de Ranrupt | PREP-03, SOT-06 | Vérification avant migration (SOT-05, INV-02, RC-LOT-08) |

### 11.2 Risques découlant de choix validés (acceptation non prononcée, à confirmer)

| ID | Risque | Choix d'origine | Mesure envisagée (non décidée) |
| --- | --- | --- | --- |
| RA-02 | Une déclaration invalide bloque la convergence globale. Toute convergence reconstruit intégralement le Caddyfile candidat. Caddy n'est rechargé que lorsque la configuration générée diffère de la configuration active et que sa validation a réussi *(OBS-R2-03)* | RC-CAND-004, 010, 017 (blocage global déjà présent en V1, RISK-005) | Validation en CI dans le dépôt d'infrastructure (QO-29) |
| RA-03 | Impossible d'appliquer une modification isolée en laissant d'autres modifications déclarées en attente | RC-CAND-004 | À définir. Dépend des conditions de versionnement des déclarations (QO-17) |
| RA-08 | Une erreur DNS d'un backend n'est détectée qu'à l'exécution | RC-CAND-003 (pas de résolution à la normalisation) | Erreur visible côté Caddy |
| RA-09 | En l'absence de qualification ACME réelle sur le Tuxedo, certains défauts liés à l'émission des certificats publics pourraient n'être détectés qu'en RC-LOT-07. Les modalités de qualification TLS restent à définir dans QO-12 *(OBS-R2-04)* | RC-CAND-011 × 015, orientation N1/N2/N3 | Modalités à définir (QO-12, ouverte). Aucune CA interne réintroduite |
| RA-10 | Les modifications manuelles du Caddyfile peuvent être perdues lors d'une convergence. Les éventuels mécanismes de signalement des divergences restent à spécifier en RC-LOT-04 *(OBS-R2-05)* | RC-CAND-018 (propriété exclusive) | À spécifier en RC-LOT-04 (QO-22). Aucune décision d'implémenter un mécanisme de détection supplémentaire |
| RA-11 | Un échec du rollback peut laisser le proxy dans un état nécessitant une intervention | RC-CAND-010 (rollback automatique et signalement explicite de son échec exigés) | Signalement explicite exigé par RC-CAND-010. Modalités de récupération ouvertes (QO-11). Aucune procédure nouvelle définie *(OBS-R2-06)* |
| RA-14 | *(r2)* Découverte tardive, en RC-LOT-08, de fichiers manuels ou d'écarts déployés sur Lavallée, après la rédaction des spécifications V2 | PREP-05 (report de l'inventaire) | La méthode de migration (QO-13) prévoit l'intégration des résultats d'INV-01 à INV-10 |

### 11.3 Risques restant à arbitrer

| ID | Risque | Contexte | Question ou décision attendue |
| --- | --- | --- | --- |
| RA-15 | *(r2)* Le clone local `../repository-controler-lavallee` suit `main` (observation Git locale). Son caractère opérationnel est probable mais non démontré (OBS-08). S'il sert à converger Lavallée, une fusion de la V2 dans `main` l'exposerait à une version incompatible | OBS-08, GIT-06, COH-20 | QO-16, avant la fusion (après RC-LOT-06) |
| RA-16 | *(r2)* Données réelles de Lavallée (domaines, adresses privées) conservées dans le dépôt du moteur générique au titre du corpus de référence | PREP-03 × PREP-03-BIS, COH-16 | QO-30, avant la production du corpus |
| RA-17 | *(r2, RT-04 de RC-LOT-01)* Des déclarations non versionnées pourraient être appliquées si aucune condition de versionnement n'est retenue | OBS-R1-01, COH-09 | QO-17 (RC-LOT-04) |
| RA-18 | *(r2, RT-10 de RC-LOT-01)* Montée de version de Caddy non maîtrisée (installation non épinglée) | V1 `install.yml`, RC-CAND-014 | QO-15 (RC-LOT-04) |

### 11.4 Devenir des risques techniques de RC-LOT-01

| RT (RC-LOT-01) | Risque | Traitement en V2 | État |
| --- | --- | --- | --- |
| RT-01 | Registre d'une infrastructure appliqué au proxy d'une autre | RC-CAND-005 (triple identité), avec 013 et 014 | Traité par décision. Qualification N2 |
| RT-02 | Changement de backend non propagé par la convergence ciblée | RC-CAND-004 (convergence ciblée supprimée) | Caduc en V2 |
| RT-03 | Migration Lavallée non équivalente faute de référence | PA-03, QO-13, QO-30 | Ouvert |
| RT-04 | Modification non commitée déployée hors préflight | QO-17, RA-17 | À arbitrer |
| RT-05 | Données de production incertaines | PREP-03 (SOT-02, SOT-05, SOT-06), PREP-05 | Méthode fixée. Vérification en RC-LOT-08 |
| RT-06 | Changement du Caddyfile principal jamais chargé | RC-CAND-019 (fichier unique) et 010 (reload conditionnel) | Traité par décisions. DEF-02 à observer en V1 |
| RT-07 | Reload en échec journalisé comme un succès, sans rollback | RC-CAND-010 (rollback). Journal : QO-20 | Partiellement traité |
| RT-08 | Faute de frappe dans un champ facultatif ignorée à l'exécution | RC-CAND-007 (validation unique, JSON Schema) | Traité par décision |
| RT-09 | Normalisation écrite en Jinja, non testable | RC-CAND-001 (Python) | Traité par décision |
| RT-10 | Montée de version de Caddy non maîtrisée | QO-15, RA-18 | À arbitrer |

---

## 12. Préparation de RC-LOT-03

### 12.1 Objectif

Établir une **référence factuelle de la V1** telle que figée par `v1-baseline` (SOT-01), pour quatre usages :

- distinguer ce qui est réellement utilisé, démontré, annoncé, défectueux ou abandonné ;
- fixer les **garanties à tester en non-régression** dans la V2 ;
- produire, hors ligne, les données d'entrée de la migration de Lavallée (corpus, sous réserve de QO-30) ;
- le tout **sans** exiger de la V2 qu'elle reproduise les fonctionnalités supprimées, et **sans** transformer un défaut historique en exigence de non-régression.

### 12.2 Grille de classement en six catégories (CONS-F06)

| Code | Catégorie | Usage dans la suite |
| --- | --- | --- |
| C1 | Comportement historique effectivement observé | Fait. Ne devient une exigence que s'il relève aussi de C2 ou de C5 |
| C2 | Garantie V1 démontrée (preuve reproductible) | Candidate à la non-régression, si elle n'est pas abandonnée (C6) |
| C3 | Garantie V1 annoncée (04E, README, CLAUDE.md) mais non démontrée | À démontrer ou à infirmer. N'est pas une exigence V2 de ce seul fait |
| C4 | Défaut historique identifié | Documenté, **jamais corrigé en RC-LOT-03**, **jamais repris comme exigence de non-régression** |
| C5 | Nouvelle garantie attendue de la V2 (arbitrage) | Qualifiée en RC-LOT-06, pas en RC-LOT-03 |
| C6 | Comportement volontairement abandonné par arbitrage | Hors non-régression. Observé seulement si la CI V1 le couvre déjà |

Un même élément peut relever de deux catégories, par exemple C3 et C4 lorsqu'une garantie annoncée est contredite.

### 12.3 Fonctionnalités V1 : usage réel, catégorie présumée et devenir

« Catégorie présumée » : classement provisoire, fondé sur RC-LOT-01 et sur le dépôt, **à confirmer en RC-LOT-03**.

| Fonctionnalité V1 | Usage réel constaté (registre) | Catégorie présumée | Devenir V2 | Non-régression ? |
| --- | --- | --- | --- | --- |
| Service simple : `/` vers un backend | 12 services sur 20 (8 fiches sur 16) | C1 (rendu hors ligne par RC-LOT-01, jamais validé par Caddy en CI) | Conservée (forme minimale, 002) | **Oui** |
| Plusieurs routes par domaine | facturier (3 routes), nextcloud (3), ×2 environnements | C1 | Conservée (002) | **Oui** |
| `strip_prefix` / `handle_path` | facturier `/app/*` (2 routes) | C1 (aucun test, RC-LOT-01 § 3) | Conservée (002) | **Oui** |
| Redirections (`redir *`, 301) | nextcloud DAV (4 routes) | C2 (`caddy adapt` en test, correctif `64c2529`) | Conservée (002) | **Oui** |
| Port HTTPS spécifique | 4 services sur 8448 (`matrix-users`, `matrix-bridges`, ×2 environnements) | C1 (C2 si un scénario Matrix de `run_tests.sh` le démontre : à confirmer) | Conservée (002, 006) | **Oui** |
| Plusieurs services par domaine (même backend, ports différents) | Matrix (×2 environnements) | C1 | Conservée sous une forme à définir (QO-04) | **Oui** |
| HTTPS automatique ACME + redirection HTTP→HTTPS | Domaines publics de production | C3 (non vérifiable sans réseau, RC-LOT-01 § 3) | Conservée (006). Vérification en N3 | **Oui**, en N3 |
| Installation de Caddy (APT officiel, service) | Usage sur les proxies non vérifié (PREP-05) | C3 (implémentée, remplacée par un stub dans les tests) | Conservée | **Oui** |
| Garde OS Debian/Ubuntu | — | C3 | À décider (QO-19) | Selon QO-19 |
| Validation intégrale avant application | Tous les modes | C2 (un seul type d'erreur testé) | Conservée | **Oui** |
| `caddy validate` avant activation | Tous les modes | C3 (implémentée, échec non testé) | Conservée (010) | **Oui** |
| Idempotence (pas de reload sans changement) | Tous les modes | C2 (testée), avec une réserve C4 (`install.yml` marque `changed` la remise en propriété de `conf.d`) | Conservée (010) | **Oui**, pour le reload |
| Sauvegarde de la configuration précédente | `conf.d.previous/` | C1 (créée, jamais relue) | Conservée sous forme de fichier (010) | Nouvelle exigence (C5) en tant que base du rollback |
| Préflight de propreté Git | Tous les modes | C2 | À décider (QO-17) | Selon QO-17 |
| Journal de déploiement côté contrôleur | Absent du poste (OBS-10) | C3 et C4 (succès seulement, écrit avant le reload) | À décider (QO-20) | Selon QO-20 |
| Mode `--check` | — | C3 et C4 (annoncé par 04E, non fonctionnel) | Non arbitré | **Non** : ne pas en faire une exigence |
| Convergence ciblée (5 cas) | Inconnu | C6 (testée en V1) | **Abandonnée** (004) | Non |
| Détection et retrait des fragments orphelins | Chaque convergence complète | C6 | **Abandonnée** (016), remplacée par la reconstruction | Non. Seul le résultat compte : « un service retiré disparaît » → **Oui** |
| CA interne staging, endpoint `root.crt` | Staging (9 domaines `.local`) | C6 (et C4 : servi en HTTPS, alors que le README annonce HTTP) | **Abandonnée** (011) | Non |
| `frontend_protocol: http` | 0 usage | C6 (et C4 : valeur ignorée) | **Abandonnée** (006) | Non |
| Plusieurs backends par route | 0 usage | C6 | **Reportée** (012) | Non |
| Séparation staging/production | Structure du dépôt | C6 | **Abandonnée** (013) | Non |
| Rollback sur échec du reload | Inexistant en V1 (04E § 9.6) | C5 | **Nouvelle** (010) | Nouvelle exigence (RC-LOT-06) |
| Vérification d'identité de cible | Inexistante en V1 (sauf `environment` en ciblé) | C5 | **Nouvelle** (005) | Nouvelle exigence (RC-LOT-06) |

### 12.4 Défauts, limites et écarts V1 à confirmer (fusion r1 + RC-LOT-01)

Les dix thèmes exigés par CONS-F06 sont marqués ★. Chaque ligne a été confrontée au rapport historique et au dépôt (lecture seule, `7106c66`). Aucune n'est corrigée.

| ID | Thème | Constat | Confrontation au dépôt (r2) | Catégorie présumée | Action RC-LOT-03 |
| --- | --- | --- | --- | --- | --- |
| DEF-08 ★ | Validation déclarative incomplète à l'exécution | Les assertions ne contrôlent ni les types, ni les plages, ni les champs inconnus. Une faute comme `strip_prefx` passe à l'exécution (RC-LOT-01 § 4, RT-08) | Le schéma porte `additionalProperties: false` (l. 7, 31), mais il n'est exécuté qu'en CI. Aucun contrôle équivalent dans `registry_load.yml` | C4 | Démontrer par un cas négatif (fiche avec champ inconnu) en laboratoire |
| DEF-09 ★ | Champs facultatifs dans le schéma mais nécessaires au rendu | `path` est facultatif (défaut `/` documenté) mais obligatoire de fait. Son omission fait échouer la génération (RC-LOT-01 § 1, § 11 n° 10) | Schéma : `"path": … "default": "/"` (l. 57, 73). `fragment.caddy.j2:20` lit `route.path` sans valeur par défaut | C3 et C4 (latent : aucune fiche ne le déclenche) | Démontrer par rendu d'une fiche sans `path` |
| DEF-10 ★ | Protection insuffisante contre une mauvaise cible | Seul garde-fou : `environment` en convergence ciblée. Le nettoyage des orphelins supprimerait la configuration d'une autre infrastructure (RC-LOT-01 § 9, RT-01) | `converge_route.yml:36-41` (comparaison `environment`). `registry_path` dérivé de `playbook_dir` (`defaults/main.yml:24`). Aucun contrôle en convergence complète | C4. La garantie V2 correspondante relève de C5 (005) | Constater sur données fictives en laboratoire, sans proxy réel |
| DEF-11 ★ | Limites du mode `--check` | Annoncé utilisable (04E l. 821), non fonctionnel : tâches `command` ignorées, assertions sur leur sortie en échec (RC-LOT-01 § 6) | Aucune tâche ne porte `check_mode` dans `tasks/*.yml` | C3 et C4. **Non arbitré pour la V2** | Démontrer sur VM de laboratoire. Ne pas en déduire une exigence V2 |
| DEF-12 ★ | Limites de la transaction de remplacement | Deux `mv` successifs : fenêtre sans `conf.d` (RISK-007, assumé en V1). Écrasement d'un fichier non géré portant un nom attendu. Propriété de `conf.d` modifiée après bascule (RC-LOT-01 § 6, § 11 n° 6) | `candidate_apply.yml:69-75` (deux `mv`). `install.yml:76` (`owner: caddy`) | C1 et C4. Mécanisme abandonné en V2 (019) | Observer sur VM. Pas de non-régression du mécanisme |
| DEF-01 ★ | Absence de rollback effectif après un échec de reload | Reload par handler différé en fin de play. Un échec laisse `conf.d/` basculé (disque ≠ mémoire), sans rattrapage (accepté par 04E § 9.6) (RC-LOT-01 § 6, RT-07) | `handlers/main.yml:8-13` (`state: reloaded`, `listen`). `candidate_apply.yml:77` (`notify`) | C1 (comportement assumé en V1). La garantie V2 relève de C5 (010) | Provoquer un échec du reload sur VM et observer l'état |
| DEF-13 ★ | Moment de la journalisation par rapport au reload | Le journal est écrit avant le reload, et seulement en cas de succès (RC-LOT-01 § 6, § 11 n° 11) | `main.yml:107` (`include_tasks: deployment_log.yml`) avant l'exécution des handlers en fin de play | C3 (04E annonce les succès et les échecs) et C4 | Observer l'ordre réel sur VM |
| DEF-04 ★ | Limites des tests existants | Installation remplacée par un stub. Reload simulé. Fiches réelles jamais rendues ni validées par Caddy en CI. Unicités jamais testées en négatif. Échec de `caddy validate` non testé. Test `root.crt` ignoré silencieusement sans Docker (RC-LOT-01 § 10) | `tests/run_tests.sh` : binaire Caddy extrait par Docker (l. 38-40), stub d'installation | C1 (limites constatées) | Exécuter `run_tests.sh` et la CI sur le tag, consigner la couverture réelle |
| DEF-05 ★ | Priorité effective des routes et redirections | Ordre déclaré supposé, mais tri des `handle` par spécificité possible dans l'adaptateur (RC-LOT-01 § 5, [H]) | `fragment.caddy.j2:20-25` (`handle` / `handle_path`) | À établir (C1) | `caddy adapt` sur facturier et nextcloud, inspection du JSON |
| DEF-06 ★ | Divergences documentaires | 16 divergences recensées par RC-LOT-01 (§ 11), plus OBS-02 à OBS-04 et OBS-12 | Confirmées par sondage (OBS-02, OBS-03, OBS-04) | C3 (garanties annoncées non tenues) | Consolider la liste. Ne corriger aucun document V1 (SOT-02) |
| DEF-02 | Changement du fichier principal sans reload | `install.yml` dépose le Caddyfile sans `notify` (RC-LOT-01 RT-06) | `notify` absent de `install.yml` (seul `candidate_apply.yml:77` notifie) | C4 | Observer sur VM |
| DEF-03 | Registre vide | La convergence échoue (comportement voulu ou non ?) | `registry_load.yml:47` (`_registry_files.files \| length > 0`) | C1 | Observer. Alimente QO-14 |
| DEF-07 | Écarts d'adresses non résolus | OBS-04, OBS-05 | — | Hors qualification : données historiques non corrigées (SOT-02) | Aucune. Vérification en RC-LOT-08 (SOT-05) |
| DEF-14 | `frontend_protocol: http` ignoré | Le service serait servi en HTTPS (RC-LOT-01 § 1, § 6) | Champ recopié dans l'en-tête seulement | C4 et C6 | Aucune (abandonné par 006) |
| DEF-15 | Retrait d'une fiche supprimée impossible par la convergence ciblée | Échec « sélection ambiguë » (RC-LOT-01 § 6, § 11 n° 8) | Résolution du domaine dans `registry_load.yml` avant toute détermination de cas | C4 et C6 | Aucune (abandonné par 004) |
| DEF-16 | `source-commit` peut mal représenter le code déployé | Propreté de `roles/` non vérifiée, ni push ni branche (RC-LOT-01 § 6) | Le préflight ne porte que sur `registry/<env>/` | C4 | Constater. Alimente QO-17 et QO-20 |
| DEF-17 | Version de Caddy non épinglée | 04E annonce 2.8.4 (RC-LOT-01 § 11 n° 14) | `install.yml` : `state: present` (l. 62, 68) | C3 et C4 | Consigner la version installée sur la VM de laboratoire. Alimente QO-15 |
| DEF-18 | IPv6 littéral non mis entre crochets | RC-LOT-01 § 6, § 8 | Aucune fiche n'utilise d'IPv6 | C4 (latent) | Aucune action obligatoire. Alimente QO-02 |

Les DEF-01 à DEF-07 de la r1 sont conservés sous leur identifiant. DEF-01 est recentré sur le rollback, et la journalisation est isolée en DEF-13. DEF-08 à DEF-18 proviennent de RC-LOT-01, confronté au dépôt.

### 12.5 Garanties opérationnelles à tester en non-régression (base du plan de qualification V2)

Ne figurent ici que des garanties de catégorie C2, C3 confirmée ou C5. Aucun défaut (C4) n'y est repris.

1. Une déclaration invalide → échec avant toute modification du proxy.
2. Un candidat invalide pour Caddy → configuration active inchangée, aucun reload.
3. Deuxième exécution sans changement → aucune modification, aucun reload.
4. Retrait d'une déclaration → le service disparaît de la configuration servie, sans affecter les autres.
5. Rendu correct des cinq motifs réels : route simple, routes multiples, `strip_prefix`, redirection `redir *`, port HTTPS spécifique avec backend partagé.
6. Reload gracieux, jamais de restart.
7. Écritures VM toujours avec `become`.
8. Nouvelles exigences V2 (C5, à qualifier en RC-LOT-06 et non en RC-LOT-03) : identité incohérente ou absente → arrêt avant modification ; échec du reload → rollback signalé.

### 12.6 Périmètre proportionné proposé pour RC-LOT-03

**Inclus :**

- exécution de la CI V1 et de `tests/run_tests.sh` sur `v1-baseline`, pour établir la couverture réelle (DEF-04, U-01) ;
- **analyse hors ligne** des déclarations historiques, à partir de `v1-baseline`, sans modification ni duplication permanente non autorisée (PREP-03). Aucun corpus de référence persistant n'est produit ni intégré avant la résolution de QO-30 (PA-03, OBS-R2-13) ;
- **une** convergence V1 complète sur une VM temporaire du Tuxedo, avec des **données de laboratoire fictives** (SOT-04, EXT-06), pour observer l'installation réelle (DEF-04), l'idempotence, le reload et son échec (DEF-01, DEF-02, DEF-13), la transaction (DEF-12), `--check` (DEF-11) et la priorité des routes (DEF-05) ;
- cas négatifs déclaratifs en laboratoire (DEF-08, DEF-09, DEF-10) ;
- classement de chaque constat selon les six catégories (§ 12.2).

**Exclus :**

- tout accès aux proxies Lavallée, même en lecture seule (PREP-05) ;
- toute convergence vers une infrastructure réelle, et toute utilisation des déclarations historiques pour une convergence (PREP-03) ;
- toute correction du code V1 ou des données historiques (SOT-02) ;
- toute conception ou implémentation de la V2 ;
- les tests de la convergence ciblée, de la CA interne et des orphelins au-delà de ce que la CI V1 couvre déjà (C6).

### 12.7 Conditions d'entrée de RC-LOT-03

**Conditions satisfaites (sous réserve de la validation définitive des livrables r3) :**

| Condition | Preuve |
| --- | --- |
| Tag, branches et source de vérité des adresses arbitrés | PREP-01, PREP-02, PREP-03 (QO-27 résolue méthodologiquement) |
| Rapport RC-LOT-01 disponible et intégré avec sa provenance | `docs/lots/RC-LOT-01-audit.md` (PREP-04), intégrité vérifiée par empreinte |
| Aucun inventaire Lavallée exigé avant RC-LOT-08 | PREP-05 |
| Instructions transitoires validées (REV-R2-04), corrigées en r3 | § 9.4 |
| Mode de transition de `CLAUDE.md` arbitré : remplacement intégral | PREP-06, complément validé r3 |
| Annotation du tag `v1-baseline` validée | REV-R2-03, § 6.4 |
| Base de création de `refactor-v2` arbitrée : commit documentaire de clôture sur `main` | PREP-02, complément validé r3 |
| Périmètre et grille de qualification définis | § 12.2 à § 12.6 |

**Conditions restant à satisfaire :**

| Condition | Responsable | Bloquante pour l'entrée ? |
| --- | --- | --- |
| Validation définitive des livrables r3 et clôture de RC-LOT-02 | Responsable | **Oui** |
| Tag `v1-baseline` créé, vérifié et publié (§ 6.3, étapes 4, 5 et 8) | Responsable | **Oui** (objet qualifié) |
| Commit documentaire (3 fichiers) sur `main` et publication (étapes 7 et 8). Intègre le rapport RC-LOT-01 avant RC-LOT-03 (DOC-05) | Responsable | **Oui** |
| Branche `refactor-v2` créée à partir du commit documentaire, après vérification de son SHA, puis publiée (étapes 9 et 10) | Responsable | **Oui** |
| Remplacement intégral de `CLAUDE.md` par les instructions transitoires validées, sur `refactor-v2`, à l'ouverture de RC-LOT-03 (PREP-06, complément r3) | Responsable, ou Claude sur autorisation explicite de la mission d'ouverture (modification de fichier, sans opération Git) | **Oui** |
| Gabarit de VM Debian ou Ubuntu temporaire disponible sur le Tuxedo | Responsable | Non pour l'entrée. Oui pour la convergence de laboratoire |
| Décision sur l'emplacement et la forme du corpus (QO-30) | Responsable | Non pour l'entrée. Oui avant la production du corpus |

**Actions réservées au responsable :** toutes les opérations Git (GIT-05, DOC-08), y compris la vérification du SHA du commit documentaire avant la création de `refactor-v2` ; la validation documentaire finale des livrables r3 et la clôture de RC-LOT-02 (GOV-10).

### 12.8 Livrable attendu de RC-LOT-03 (proposition)

`docs/lots/RC-LOT-03-qualification-v1.md` (nom à valider), sur `refactor-v2`, contenant :

- le tableau du § 12.3, avec des catégories confirmées et des preuves ;
- les défauts DEF confirmés ou infirmés, sans correction ;
- la liste définitive des garanties de non-régression (C2, C3 confirmée), distinguée des nouvelles garanties V2 (C5) ;
- l'emplacement du corpus de référence, conformément à la décision sur QO-30 ;
- la version des outils utilisés (Ansible, Caddy, OS de la VM) et le statut CI observé du tag ;
- les limites de la qualification.

L'inventaire des proxies Lavallée **ne fait plus partie** de ce livrable (PREP-05).

### 12.9 Prérequis de RC-LOT-08 (transférés par PREP-05 et PREP-03)

- Autorisation humaine distincte pour un inventaire **en lecture seule** des proxies Lavallée.
- Contrôles INV-01 à INV-10 (registre, PREP-05), dont la vérification des adresses et noms d'hôtes (INV-02, qui solde OBS-04 et OBS-05, SOT-05) et la version du moteur ayant généré les fragments (INV-07, qui solde U-02).
- Questions QO-24, QO-26 et QO-13 (exécution), topologie future de Lavallée (RC-CAND-013).

**À ne pas confondre :** la vérification des dépendances Git de Lavallée (clone suivant `main`, GIT-06) est un prérequis de la **fusion de la V2 dans `main`** (après RC-LOT-06, QO-16). Ce n'est pas un contrôle de l'inventaire opérationnel.

---

## 13. Critères de clôture de RC-LOT-02

| Critère | Statut | Preuve |
| --- | --- | --- |
| Les 20 décisions validées sont intégralement documentées | ✅ Atteint | Registre : 20 entrées VALIDÉ. Champs « Décision » inchangés en r2 |
| RC-CAND-009 est explicitement classée sans objet | ✅ Atteint | Registre, entrée RC-CAND-009 |
| Les sept arbitrages préparatoires sont intégrés dans une section distincte | ✅ Atteint (r2) | Registre, section « Arbitrages préparatoires » : 7 entrées VALIDÉ |
| Les trois corrections rédactionnelles sont appliquées | ✅ Atteint (r2) | Registre : RC-CAND-004, 011 et 017 (COH-22) |
| Aucune décision technique nouvelle n'est introduite | ✅ Atteint (à confirmer par le responsable) | Les points nouveaux sont formulés en questions (QO-30). *(r3)* La base de `refactor-v2` et le remplacement intégral de `CLAUDE.md` sont des compléments **validés par le responsable**, consignés à part au registre |
| Aucun arbitrage rejeté n'est réintroduit | ✅ Atteint | Pas de CA interne (OBS-R1-03), pas de `v1-maintenance` (GIT-07), pas de convergence ciblée |
| Aucun inventaire opérationnel Lavallée n'est exigé avant RC-LOT-08 | ✅ Atteint (r2) | § 12.6, § 12.7, § 12.9 |
| Les conditions d'entrée de RC-LOT-03 sont cohérentes | ✅ Atteint | § 12.7 : conditions satisfaites, à satisfaire, actions du responsable |
| Les réserves bloquantes et non bloquantes sont distinguées | ✅ Atteint | Ci-dessous |
| Les compteurs correspondent aux entrées réelles | ✅ Atteint | 21 + 7 entrées au registre. 30 QO (28 ouvertes, 1 résolue, 1 close). 18 RA (7 + 7 + 4) |
| Les documents normatifs sont distingués des rapports historiques | ✅ Atteint | Registre, règles de lecture 2, 8 et 9. Avertissement en tête de `docs/lots/RC-LOT-01-audit.md` |
| Les opérations Git restent réservées au responsable | ✅ Atteint | § 6 : commandes présentées, non exécutées |
| Aucun code source ni aucune configuration opérationnelle n'a été modifié | ✅ Atteint | Contrôle `git status` final : uniquement des fichiers non suivis dans `docs/` |
| *(r3)* Les treize observations de la revue r2 sont intégrées | ✅ Atteint | OBS-R2-01 à 06 (§ 4, § 11), 07 à 09 (§ 6.2, § 6.4), 10 à 13 (§ 9.3, § 9.4) |
| *(r3)* PREP-02 est harmonisé (base de `refactor-v2`) | ✅ Atteint | Registre PREP-02. Rapport § 3, § 6.1, § 6.3 (étapes 7 et 9), § 12.7, § 13 |
| *(r3)* Les 63 champs normatifs architecturaux sont inchangés | ✅ Atteint | Comparaison automatisée r2/r3 des champs Statut, Option retenue et Décision |
| *(r3)* Le classement des risques est conservé | ✅ Atteint | 18 RA : 7 / 7 / 4 |
| *(r3)* Le tag, le commit documentaire et la branche ne sont pas réalisés | ⏳ Opérations à effectuer par le responsable | § 6.3. Aucune preuve de réalisation à la date de la r3 |

**Réserves bloquantes pour la clôture :** aucune, en dehors de la validation humaine elle-même (GOV-10).

**Réserves non bloquantes :**

- R1 — ~~rapport RC-LOT-01 indisponible~~ **levée** (r2) : rapport intégré. Son versionnement relève du responsable ;
- R2 — écarts d'adresses non résolus (OBS-04, OBS-05) : méthode fixée (PREP-03), vérification en RC-LOT-08 ;
- R3 — quatre règles V1 non arbitrées (QO-17 à QO-20) : traitement en RC-LOT-04 ;
- R4 — ~~fork Gîtes absent de la roadmap~~ **levée** (r1) : hors périmètre actuel (QO-25 close) ;
- R5 — documents de spécification amont absents du commit de référence (OBS-09, OBS-R2-07). Un versionnement ailleurs n'est pas exclu. Mention dans l'annotation du tag (U-03) ;
- R6 — statut CI et version déployée non vérifiés (OBS-10) : consignés (U-01, U-02). Ils ne conditionnent pas le tag (PREP-01) ;
- R7 — ~~doublon non suivi du rapport RC-LOT-01~~ **levée** (r3) : identité confirmée par le responsable (OBS-13). La copie était absente au début de la r3. À revérifier à l'étape 1 de la procédure ;
- R8 — ~~corrections factuelles de dénombrement (OBS-12)~~ **levée** (finalisation r3) : dénombrements confirmés par une vérification indépendante (REV-R3-04) ;
- R9 — *(r2)* question QO-30 (corpus) : ouverte, affectée à RC-LOT-03, à trancher avant toute production d'un corpus persistant. Elle ne bloque ni la clôture ni l'entrée en RC-LOT-03 ;
- R10 — ~~commit de base de `refactor-v2`~~ **levée** (r3) : complément validé de PREP-02.

---

## 14. Verdict final

**CONSOLIDATION R3 TERMINÉE AVEC RÉSERVES — VALIDATION HUMAINE REQUISE.**

La r3 intègre les treize observations de la revue r2. Elle harmonise PREP-02 et enregistre les compléments validés de PREP-02 et de PREP-06. Les 20 décisions architecturales, la décision sans objet et les 7 arbitrages préparatoires sont conservés : les 63 champs normatifs architecturaux sont inchangés. Le classement des 18 risques (7 / 7 / 4) est maintenu, et sa validation ne vaut pas acceptation des risques des classes 11.2 et 11.3. L'annotation validée du tag est reproduite au § 6.4. Les instructions transitoires corrigées couvrent les onze règles GOV.

Réserves non bloquantes : R2, R3, R5 et R6 (traitements prévus dans les lots ultérieurs) et R9 (QO-30, ouverte en RC-LOT-03). R8 est levée : les dénombrements d'OBS-12 sont confirmés (REV-R3-04). Le tag `v1-baseline`, le commit documentaire et la branche `refactor-v2` restent à réaliser par le responsable.

La validation documentaire finale et la clôture de RC-LOT-02 relèvent exclusivement du responsable du projet (GOV-10).
