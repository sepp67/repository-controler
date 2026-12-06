<!--
  En-tête de provenance ajouté lors de RC-LOT-02, révision r2 (arbitrage préparatoire PREP-04).
  Seul cet en-tête a été ajouté. Le texte historique commence immédiatement après la ligne
  « DÉBUT DU RAPPORT HISTORIQUE » et n'a fait l'objet d'aucune réécriture (règle DOC-02).
-->

> **Avertissement — document historique non normatif (DOC-04, GOV-09).**
> Ce rapport est conservé à titre de trace. Il n'introduit aucune exigence pour Repository Controller V2.
> Ses recommandations, ses options et ses statuts « À arbitrer » sont **remplacés** par les décisions
> consignées dans `docs/RC-LOT-02-registre-arbitrages.md`. En cas de divergence, le registre prévaut.

## Métadonnées de provenance (ajoutées en RC-LOT-02 r2)

| Champ | Valeur | Niveau de vérification |
| --- | --- | --- |
| Lot | RC-LOT-01 — Audit architectural et technique de Repository Controller | Déclaré par le rapport (ligne « Mission ») |
| Date de l'audit | 2026-12-05 | Déclarée par le rapport. Non vérifiable indépendamment |
| Rédacteur | Non indiqué dans le rapport original | Non vérifiable. À compléter par le responsable s'il le souhaite |
| Source auditée | Archive `repository-controler-main.zip`, export sans historique Git | Déclarée par le rapport. L'archive n'était pas disponible lors de RC-LOT-02 |
| Commit de référence | `7106c6628cc07da8bb8a5861e6390960d2d23900` (futur tag `v1-baseline`, PREP-01) | **Correspondance probable, non prouvée** (voir ci-dessous) |
| Fichier source de l'intégration | `docs/RC-LOT-01-rapport-audit.md`, fourni par le responsable, non suivi par Git, 567 lignes, SHA-256 `32d297795f320c9c77305be66f929dc14c6e3278e0a3e8d431bee9c56eaeadbb` | Constaté le 2026-12-05 |
| Intégrité | Le texte qui suit la ligne « DÉBUT DU RAPPORT HISTORIQUE » est une copie octet pour octet du fichier source : même empreinte SHA-256. Contrôle reproductible : `tail -n +48 docs/lots/RC-LOT-01-audit.md \| sha256sum` | Vérifiée lors de l'intégration |
| Contrôle des secrets | Aucun mot de passe, jeton, clé ni adresse e-mail. Une seule adresse IP citée, privée et déjà présente dans le dépôt (`192.168.1.17`) | Recherche effectuée lors de l'intégration |
| Statut | Rapport historique **non normatif** | DOC-04 |
| Lien avec RC-LOT-02 | Ce rapport a proposé les décisions candidates RC-CAND-001 à RC-CAND-010. RC-LOT-02 les a arbitrées, avec RP-01, RP-10 et RC-CAND-011 à RC-CAND-019 issues des séances d'arbitrage | Voir le registre RC-LOT-02 |

**Correspondance entre l'archive auditée et le commit `7106c66`.** Le dépôt réel a été recoupé avec le rapport en lecture seule :

- les 13 zones du tableau « État initial du dépôt » ont exactement le nombre de lignes annoncé à HEAD `7106c66`, une fois exclus les README pour `defaults`, `handlers` et `meta` ;
- le backend cité pour `registry/production/lavallee-website.yml` (`192.168.1.14`, ligne 17) n'existe qu'à partir du commit `7106c66`, puisque le commit précédent porte `192.168.1.36` ;
- les références de lignes contrôlées par sondage correspondent (`registry_load.yml:214`, `fragment_render.yml:45`, `defaults/main.yml:24,28`, `facturier.yml:25,34`, `keycloak.yml:20`).

Ces éléments rendent la correspondance très probable. Ils ne la prouvent pas : l'archive ne contient pas `.git` et n'a pas pu être comparée fichier par fichier.

**Limites de l'audit initial**, rappelées sans modifier le texte (voir le § 16 du rapport) :

- ni Ansible, ni Caddy, ni Docker n'étaient disponibles, donc **aucun test d'intégration n'a été exécuté** ;
- `tests/run_tests.sh` et `caddy validate` n'ont pas tourné ;
- les hypothèses sur le comportement de Caddy (HTTPS d'un site sans schéma, tri des blocs `handle`, résolution DNS des upstreams) ne sont pas confirmées ;
- l'audit ne disposait d'aucun historique Git et d'aucun lien avec le dépôt source `devops_staging_prod_infra`.

**Écart factuel relevé lors de RC-LOT-02.** Le résumé exécutif indique que « 2 services sur 20 » écoutent sur un port autre que 443. Le dépôt en compte 4 : `matrix-users` et `matrix-bridges`, en staging et en production. Conformément à DOC-02, le texte historique n'est pas corrigé.

---

<!-- DÉBUT DU RAPPORT HISTORIQUE (texte original non modifié) -->

# Rapport d'audit RC-LOT-01 — Repository Controller

- Mission : RC-LOT-01 — Audit architectural et technique de Repository Controller
- Date : 2026-12-05
- Objet audité : archive `repository-controler-main.zip` (export sans historique Git)
- Nature : audit en lecture seule ; aucun fichier du dépôt n'a été modifié. L'analyse a porté sur une copie extraite de l'archive ; les seuls scripts écrits sont des scripts de lecture seule, placés hors de cette copie.

Conventions : **[F]** fait observé · **[I]** interprétation · **[H]** hypothèse · **[R]** recommandation · **[V]** décision déjà validée · **[A]** à arbitrer. Les chemins sont relatifs à la racine du dépôt ; `R/` désigne `roles/reverse_proxy/`.

---

## 1. Résumé exécutif

1. **Le moteur est sain et à conserver.** [F] L'espace candidat, `caddy validate`, la bascule par renommage, le reload déclenché seulement après un vrai changement, l'en-tête `managed-by` et le préflight Git sont correctement implémentés et testés. [I] Il ne faut pas les réécrire.
2. **Il existe déjà une frontière exploitable dans le moteur.** [F] `candidate_build.yml` ne consomme qu'une liste `{project_name, domain, service}` (`R/tasks/candidate_build.yml:21-28`). [I] Une couche de normalisation peut s'insérer entre `registry_load.yml` et cette liste, sans toucher la construction, la validation ni l'application.
3. **Le modèle de déclaration est surdimensionné pour les besoins réels.** [F] Les 16 fiches contiennent 20 services publiés et 28 routes au total. Les 24 backends sont tous nommés `primary`, aucune route n'a plusieurs backends, tout est en `https`, et seuls 2 services sur 20 écoutent sur un port autre que 443 (8448, Matrix). [I] Quatre niveaux d'imbrication et quatre identifiants obligatoires servent surtout le moteur, pas l'opérateur.
4. **Trois défauts fonctionnels sont latents, mais aucune fiche actuelle ne les déclenche.**
   - Omettre `path` fait échouer la génération (vérifié par rendu).
   - `frontend_protocol: http` est ignoré, ce qui sert le service en HTTPS.
   - Une fiche supprimée ne peut pas être retirée par `converge-route.yml`.
5. **La mutualisation entre infrastructures comporte un risque majeur non couvert.** [F] Rien ne lie un registre à un proxy précis. [I] Si l'on lance le registre de Ranrupt contre le proxy de Lavallée, `converge-proxy.yml` supprimerait tous les fragments gérés de Lavallée comme orphelins, dans une transaction valide.
6. **RP-10 est faisable, mais deux points du contrat illustratif doivent être tranchés.** [I] Il faut une référence au niveau de la route, pas seulement de la fiche, car Facturier vise deux ports. Il faut aussi définir comment un changement de backend se propage, car la convergence ciblée ne régénère qu'un service.
7. **Les tests couvrent la logique mais aucune donnée réelle.** [F] Les 16 fiches réelles ne passent jamais par la génération ni par `caddy validate` en CI. [R] Un jeu de tests figeant le rendu actuel des fichiers Caddy est le préalable indispensable à toute refonte.
8. **La documentation est partiellement périmée.** [F] `CLAUDE.md` impose 04E comme « seule source de vérité », ce qui bloquera RC-LOT-02 si cette règle n'est pas révisée.

---

## 2. État initial du dépôt

**Git** : [F] l'archive ne contient pas de `.git`. La branche, le commit HEAD, l'état du working tree et l'historique ne sont pas vérifiables. [H] Le nom `repository-controler-main.zip` correspond à un export GitHub de la branche `main`. [F] Le préflight exige un dépôt Git (`R/tasks/preflight.yml:40-56`), donc l'archive telle quelle ne peut rien exécuter.

| Zone | Contenu | Lignes | État [F] |
| --- | --- | --- | --- |
| `R/tasks/` | 10 fichiers | 1 019 | Implémenté |
| `R/templates/` | `Caddyfile.j2`, `fragment.caddy.j2` | 65 | Implémenté |
| `R/defaults`, `handlers`, `meta` | — | 63 | Implémenté |
| `playbooks/` | `converge-proxy.yml`, `converge-route.yml` | 70 | Implémenté |
| `registry/staging/` | 9 fiches | 248 | Données réelles |
| `registry/production/` | 7 fiches | 208 | Données réelles, 4 au statut incertain (§ 11) |
| `inventories/` | 1 hôte par environnement | 49 | Données réelles |
| `schemas/` | Schéma JSON + `validate_registry.py` | 148 | Implémenté |
| `tests/` | `run_tests.sh`, `check_become.py` | 807 | Implémenté |
| `.github/workflows/ci.yml` | 2 jobs | 63 | Implémenté |
| `docs/` | 04E, 06B, `MIGRATION-NOTES.md` | 1 734 | Partiellement périmé |
| `CLAUDE.md`, `README.md` | — | 313 | `CLAUDE.md` périmé |

**Composants obsolètes, incomplets ou inutilisés :**

- **README de sous-répertoires** [F] : `playbooks/README.md:3`, `schemas/README.md:3`, `R/tasks/README.md:3` et `R/templates/README.md:3` annoncent « Vide par construction » alors que le code est présent.
- **`conf.d.previous/`** [F] : créé à chaque bascule (`R/tasks/candidate_apply.yml:68-71`), jamais relu.
- **`backend_id`** [F] : obligatoire et validé (`R/tasks/registry_load.yml:177-195`), mais absent du template, du nommage et du ciblage.
- **`frontend_protocol`** [F] : validé (`registry_load.yml:126`), mais seulement recopié dans l'en-tête (`fragment.caddy.j2:8`), jamais utilisé pour générer Caddy.
- **Gestion explicite de la CA staging** [F] : aucune tâche n'existe, alors que 04E en prévoit une (§ 9.1 étape 4 et RISK-001).

---

## 3. Cartographie fonctionnelle

Statuts : **I** implémentée · **P** partielle · **D** documentée seulement · **NV** non vérifiable ici (Ansible, Caddy et le démon Docker sont absents de l'environnement d'audit).

| Fonctionnalité | Fichiers | Dépendances | Statut | Usage réel | Tests |
| --- | --- | --- | --- | --- | --- |
| Préflight Git | `R/tasks/preflight.yml:31-83` | git sur le contrôleur | I | Chaque exécution | Registre propre et registre sale |
| Chargement et asserts | `R/tasks/registry_load.yml:35-210` | `lookup('file')`, `from_yaml` | P : pas de contrôle de type, de plage ni de champ inconnu | Chaque exécution | Un seul cas négatif (`routes: []`) |
| Schéma JSON | `schemas/registry-entry.schema.json`, `validate_registry.py` | jsonschema | I | 16/16 fiches valides (vérifié) | CI |
| Résolution `domain → project_name` | `registry_load.yml:218-238` | — | I | Ciblage | Domaine inexistant |
| Génération d'un fichier Caddy par service | `fragment_render.yml`, `fragment.caddy.j2` | `preflight_git_sha` | P : `path` omis provoque un échec | 20 services | Présence de lignes d'en-tête |
| `reverse_proxy` à plusieurs backends | `fragment.caddy.j2:28` | — | I | 0 cas | Aucun |
| Redirection | `fragment.caddy.j2:35` | — | I | Nextcloud, 2 routes par environnement | `caddy adapt` + contrôle du JSON |
| `strip_prefix` | `fragment.caddy.j2:22-23` | — | I | Facturier `/app/*` | Aucun |
| `frontend_protocol` | Schéma, asserts | — | D | 100 % `https` | Aucun |
| Espace candidat + validation | `candidate_build.yml`, `candidate_validate.yml` | caddy sur la VM | I | Toujours | Indirect |
| Bascule + reload conditionnel | `candidate_apply.yml:34-81`, `R/handlers/main.yml` | GNU diff, systemd | I | Toujours | Marqueur qui simule le reload |
| Convergence complète + orphelins | `R/tasks/main.yml:36-104` | En-têtes | I | `converge-proxy.yml` | Succès, échec intégral, orphelins |
| Convergence ciblée (5 cas) | `R/tasks/converge_route.yml` | En-têtes | I | `converge-route.yml` | 5 cas + ambiguïté |
| Installation + garde OS | `R/tasks/install.yml` | APT Cloudsmith | I / NV | Convergence complète | Remplacé par un stub ; seule la ligne `validate:` est testée |
| Endpoint `root.crt` | `Caddyfile.j2:9-24` | `tls internal` | P : servi en HTTPS, pas en HTTP | Staging | Docker ; ignoré silencieusement sans Docker |
| ACME production | `Caddyfile.j2:2-3` | — | I / NV | Production | Rendu + validation |
| Journal de déploiement | `R/tasks/deployment_log.yml` | `$HOME` du contrôleur | P : succès seulement | Toujours | Présence de lignes JSON |
| Contrôle statique de `become` | `tests/check_become.py` | PyYAML | I | — | CI |
| Mode `--check` | — | — | D, non fonctionnel | — | Aucun |
| Initialisation explicite de la CA | — | — | D | — | Aucun |

---

## 4. Analyse du modèle déclaratif

**Structure** [F] (schéma, `$defs` lignes 29-96) : fiche → `published_services[]` → `routes[]` → `backends[]` ou `redirect`. Il y a 4 niveaux et 4 identifiants obligatoires : `project_name`, `service_id`, `route_id`, `backend_id`.

| Champ | Obligatoire | Valeur implicite | Utilisé par le moteur pour | Dérivable ? [I] |
| --- | --- | --- | --- | --- |
| `project_name` | Oui | — | Nom de fichier, en-tête, orphelins | Oui : c'est déjà le nom du fichier (`registry_load.yml:65`) |
| `domain` | Oui | — | Adresse de site, ciblage | Non |
| `service_id` | Oui | — | Nom de fichier, ciblage | Oui, à partir du port |
| `listen_port` | Oui | Aucune | Adresse de site (`fragment.caddy.j2:18`) | Défaut 443 possible |
| `frontend_protocol` | Oui | — | En-tête seulement | À supprimer ou à rendre effectif |
| `route_id` | Oui | — | En-tête, rapport du ciblage | Oui |
| `path` | Non | `/` documenté, non appliqué | `handle` / `handle_path` | — |
| `handler` | Oui | — | Choix entre `reverse_proxy` et `redir` | Oui, d'après le champ présent |
| `strip_prefix` | Non | `false` (`default(false)`, ligne 22) | `handle_path` | — |
| `backend_id` | Oui | — | Aucun usage | Supprimable |
| `host`, `target_port` | Oui | — | `reverse_proxy` | Remplaçables par une référence (RP-10) |
| `redirect.*` | Si redirection | — | `redir *` | Code par défaut possible |

**Redondances** [F] :

- `project_name` répète le nom du fichier.
- `handler` répète ce qu'exprime la présence de `backends` ou de `redirect`. Ce doublon justifie 4 asserts (`registry_load.yml:162-166`) et un `oneOf` dans le schéma.
- Des destinations sont recopiées : `192.168.1.17:18081` deux fois dans `registry/production/facturier.yml:25,34`, et le port Synapse deux fois par fiche Matrix.
- Les 7 paires de fiches staging/production ne diffèrent que par `domain` et `host` (diff vérifié pour les 7).

**Répartition de la validation** [F] : aucune couche ne voit l'ensemble.

| Contrainte | Schéma (CI) | Asserts (exécution) |
| --- | --- | --- |
| Format des identifiants | Oui | Oui |
| Unicités composites | Non | Oui (`registry_load.yml:92-195`) |
| Nom de fichier = `project_name` | Non | Oui |
| FQDN, types, plages, codes 3xx | Oui | Non |
| Champ inconnu interdit | Oui | Non : une faute de frappe comme `strip_prefx` passe à l'exécution |
| Unicité de `domain` | Non | Seulement en mode ciblé |
| Unicité de `path` dans un service | Non | Non |

**Dépendances entre entités** [F] : les seules dépendances sont internes à une fiche. Aucune référence ne relie deux fiches, ce qui changera avec RP-10.

**Origine de la complexité** [I] :

1. **Matrix (ARB-001)** a introduit le niveau « service » pour 2 cas sur 20, mais il pèse sur toutes les fiches.
2. **Le nommage des fichiers Caddy** (`fragment_render.yml:45`) impose des identifiants sans `_` : c'est un besoin du moteur reporté sur l'opérateur.
3. **Le ciblage par `route_id`** a créé un identifiant par route, alors que l'action porte toujours sur un service entier (§ 6).
4. **Le refus de toute valeur implicite** (04E § 6.10) a rendu explicites des constantes : `443`, `https`, `web`, `default`, `primary`, `reverse_proxy`.
5. **Des anticipations sans usage** : plusieurs backends, `backend_id` « pour de futures opérations ciblées » (04E l. 334), frontal `http`.

[I] Aucun champ n'est inutile pour le moteur, mais la plupart peuvent être dérivés.

---

## 5. Catalogue des cas d'utilisation réels

| Famille | Exemple réel [F] | Besoin du moteur | Statut |
| --- | --- | --- | --- |
| Proxy HTTPS simple (12 services sur 20) | `registry/production/element-web.yml:8,20-21` : `element.lavallee.tech` vers `192.168.1.23:8080` | domaine, hôte, port | Actuel |
| Plusieurs routes sur un domaine | `registry/production/facturier.yml:19-44` : `/app/*`, `/api/*`, `/` | routes, `path` | Actuel (2 fiches) |
| Plusieurs ports d'écoute | `registry/production/matrix-users.yml:14-36` : 443 et 8448 vers `192.168.1.20:8008` | 2 blocs de site | Actuel (2 fiches) |
| Suppression de préfixe | `facturier.yml:20-22` | `handle_path` | Actuel (1 route) |
| Redirections | `registry/production/nextcloud.yml:16-28` : `.well-known` vers `/remote.php/dav/`, code 301 | `redir *` | Actuel |
| WebSocket | Matrix, Element, Nextcloud, sans champ dédié | Natif dans Caddy | Actuel, implicite |
| Plusieurs backends | Seulement l'exemple 04E § 6.12.5 | — | Anticipé |
| En-têtes HTTP | Aucun | — | Absent |
| TLS par fiche | Aucun ; TLS global (`Caddyfile.j2:2-6`) | — | Global seulement |
| Frontal en HTTP clair | Aucun | Non supporté en pratique | Anticipé |

**Points d'attention :**

- [F] Pour Matrix, client et fédération visent le même port backend.
- [I] L'ordre des routes est imposé par 04E § 6.4, mais l'adaptateur Caddyfile trie lui-même les blocs `handle` par spécificité. [H] À confirmer avec `caddy adapt`.
- [H] Pour Ranrupt, Guacamole est servi par défaut sous `/guacamole/`. Publier `/` demandera soit d'ajouter un préfixe, soit de configurer l'application. Ce cas n'existe pas aujourd'hui.

---

## 6. Analyse du moteur de déploiement

**Déroulement de `converge-proxy.yml`** [F] :

1. Préflight (`preflight.yml:40-81`) : `rev-parse`, puis `git status --porcelain` sur `registry/<env>/`, puis capture du SHA.
2. Installation (`install.yml:21-106`) : garde OS, APT, `Caddyfile` validé (l. 91-99), service actif.
3. Chargement (`registry_load.yml:35-216`) : toutes les fiches ; un seul échec arrête tout.
4. `main.yml:41-90` : services attendus, lecture des fichiers Caddy actifs, signalement des fichiers non gérés, repérage des orphelins.
5. `candidate_build.yml:45-91` : suppression puis recréation du candidat, copie de l'actif, génération, retrait des orphelins.
6. `candidate_validate.yml:31-52` : `Caddyfile` temporaire, `caddy validate`, nettoyage en `always`.
7. `candidate_apply.yml:34-81` : `diff -rq -I` ; sans différence, abandon du candidat ; sinon deux `mv` et notification du reload.
8. `deployment_log.yml` : ligne JSON.
9. Fin du play : le reload s'exécute.

**`converge-route.yml`** [F] saute l'installation et vérifie `environment` (`converge_route.yml:32-43`). Il détermine ensuite un cas (l. 115-123) :

- `PRESENT` et `ABSENT_SERVICE_PRESENT` déclenchent exactement la même action (l. 132-146). [I] `route_id` ne sert donc qu'au rapport.
- Une fiche supprimée fait échouer la résolution du domaine (`registry_load.yml:227-234`) avant toute détermination de cas.

| Mécanisme | Contribution réelle | Garantie non démontrée ou écart |
| --- | --- | --- |
| Chargement | Lecture complète avant action | YAML vide ou invalide : erreur Ansible brute |
| Validation syntaxique | Élevée en CI | Absente à l'exécution |
| Validation sémantique | Élevée | Jamais exécutée en CI sur les fiches réelles |
| Normalisation | Inexistante | Défaut de `path` non appliqué (vérifié) |
| Génération | Bonne | `frontend_protocol` ignoré. [H] Un nom de site sans `http://` est servi en HTTPS par Caddy. IPv6 non entre crochets (l. 28) |
| Nommage | Élevée : identité sans index | Contrainte reportée sur l'opérateur |
| Configuration candidate | Élevée | — |
| Détection des conflits | Déléguée à `caddy validate` | Domaine dupliqué entre fiches non détecté avant la génération |
| Validation Caddy | Élevée | Pas de contrôle sémantique (d'où le test `caddy adapt`) |
| Application | Élevée | Deux `mv` : une fenêtre sans `conf.d` (RISK-007, risque assumé) |
| Rollback | Faible : `conf.d.previous` jamais utilisé | Un reload en échec laisse une configuration non chargée sur disque |
| Fichier principal | Moyenne | Hors candidat, et aucune notification de reload (`install.yml:91-99`) |
| Convergence complète | Élevée | Écrase un fichier non géré qui porte un nom attendu (`main.yml:21-25` le reconnaît) |
| Convergence ciblée | Moyenne | Retrait d'une fiche supprimée impossible |
| Suppression des obsolètes | Élevée (testée) | — |
| Journalisation | Audit seulement | Succès seulement ; écrite avant le reload (`main.yml:106` contre les handlers en fin de play) |
| Contrôles Git | Élevée pour le registre | Ni push, ni branche, ni propreté de `roles/` vérifiés : `source-commit` peut mentir sur le code déployé |
| Idempotence | Élevée (testée ; `-q -I` vérifié avec GNU diff 3.10) | Après une bascule, `conf.d` appartient à root et `install.yml:72-79` le repasse à caddy (tâche marquée `changed`) |
| `--check` | — | Non fonctionnel : les tâches `command` sont ignorées et les asserts qui lisent leur sortie échouent |

---

## 7. Analyse des couplages architecturaux

| Couple | Degré [F/I] | Preuve |
| --- | --- | --- |
| Déclaration ↔ modèle interne | **Total** : il n'y a pas de modèle interne | `registry_load.yml:214` expose les données brutes telles quelles |
| Déclaration ↔ validation | Fort, et dédoublé | Les noms de champs sont codés en dur dans 13 asserts et dans le schéma |
| Déclaration ↔ génération | Fort | `fragment.caddy.j2` lit `route.path`, `route.handler`, `backend.host`, etc. |
| Déclaration ↔ convergence ciblée | Fort | `converge_route.yml:51-75` parcourt `published_services`, `routes` et `route_id` |
| Déclaration ↔ convergence complète | Moyen | `main.yml:45` (`subelements('published_services')`), identité `project/service` |
| Génération ↔ application | **Faible** | `candidate_build/validate/apply` ne connaissent que des noms de fichiers et la liste `{project_name, domain, service}` |
| Inventaire ↔ moteur | Moyen | `hosts: proxy` (playbooks), `environment_name`, `registry_path` dérivé de `playbook_dir` (`defaults/main.yml:24`) |
| Données Lavallée ↔ code | **Très faible** | Seulement `meta/main.yml:10` (auteur), le `$id` du schéma, et `validate_registry.py:25-26` (staging/production codés en dur) |

**Frontières exploitables** [I] :

- **Frontière A, après `registry_load`.** Une normalisation produirait la forme canonique actuelle (3 niveaux, défauts remplis, identifiants dérivés). La génération, `converge_route`, `main` et `candidate_*` resteraient inchangés.
- **Frontière B, à l'entrée de `candidate_build`.** Le contrat est déjà propre. Si l'on choisissait plus tard de refondre le ciblage, cette frontière resterait stable.

**Couche de normalisation, étudiée et non acquise :**

- *Pour* : elle préserve tout le moteur testé, elle isole RP-10 (la résolution des références se fait dans la normalisation), et elle permet des tests unitaires.
- *Contre* : elle ajoute une étape à maintenir. Si elle est écrite en Jinja, elle sera difficile à tester. Elle risque aussi de pérenniser le modèle canonique à 3 niveaux comme syntaxe d'entrée, ce qui contredirait RP-01.
- [I] Une implémentation en Python (plugin de filtre Ansible ou script appelé par le rôle), partagée avec la CI, résoudrait aussi le dédoublement schéma/asserts. Voir RC-CAND-001 et RC-CAND-007.

---

## 8. Impact de l'inventaire central des backends (RP-10)

[V] RP-10 est validé ; les exemples ne constituent pas un contrat.

| Sujet | Constat et conséquence |
| --- | --- |
| Identification unique | [R] Un identifiant `[a-z0-9-]+` unique par environnement et par infrastructure |
| Emplacement | [F] `registry_load.yml:35-39` traite tout `*.yml` de `registry/<env>/` comme une fiche. Un `backends.yml` à cet endroit casserait le chargement. [F] Le préflight ne contrôle que `registry/<env>/` (`preflight.yml:60`). [R] L'inventaire doit vivre sous la zone contrôlée par le préflight, sinon il faut étendre le préflight. Une modification non commitée d'un backend ne doit jamais pouvoir être déployée |
| Résolution | [R] Pendant la normalisation, avant toute génération, dans les deux modes |
| Intégrité référentielle | [R] Une référence inexistante bloque la convergence en entier (cohérent avec ARCH-CAND-013). Un backend inutilisé produit un avertissement, pas un échec |
| Réutilisation | [F] Déjà utile : Facturier et Matrix réutilisent une même destination |
| Plusieurs services sur un hôte | [I] Si le backend est un couple hôte+port, un changement d'IP d'hôte demande N modifications. Un niveau « hôtes » éviterait cela, mais deviendrait inutile avec le DNS interne. [A] |
| Environnements | [R] Un inventaire par environnement, avec les mêmes identifiants logiques en staging et en production |
| IP et noms DNS | [F] Le champ `host` accepte déjà n'importe quelle chaîne (schéma l. 84). [H] Caddy résout un nom d'hôte amont au moment de la connexion, donc le nom DNS reste tel quel dans la configuration Caddy. [F] Un IPv6 littéral n'est pas mis entre crochets (`fragment.caddy.j2:28`) |
| Suppression ou modification d'un backend utilisé | [I] Suppression : échec de validation, ce qui est voulu. Modification : tous les services qui le référencent doivent être régénérés |
| Convergence ciblée | [I] **Risque principal** : `converge-route.yml` ne régénère qu'un service (`converge_route.yml:132-139`). Après un changement d'IP, les autres services restent avec l'ancienne IP, sans alerte. [R] Imposer `converge-proxy.yml` pour tout changement d'inventaire, ou cibler par backend |
| Validation transactionnelle | Inchangée : le candidat complet est toujours validé |
| Identifiants des fichiers Caddy | Non affectés si le nommage par service est conservé. [R] Ajouter à l'en-tête la référence du backend |
| Contrat illustratif | [I] `backend:` au niveau de la fiche ne couvre pas Facturier (2 ports) ni Nextcloud (redirections). Il faut une référence au niveau de la route, ou une fiche minimale extensible |
| Domaine d'exemple | [H] `cloud.ranrupt.lavallee.tech` place Ranrupt sous le domaine de Lavallée, ce qui crée une dépendance DNS entre infrastructures dites indépendantes. À confirmer |

**Risques introduits** :

- un changement de backend non propagé par le ciblage ;
- une validation qui dépend désormais de deux fichiers ;
- une modification non commitée hors du périmètre du préflight ;
- une collision d'identifiants entre infrastructures si l'inventaire est partagé.

---

## 9. Mutualisation entre Ranrupt et Lavallée

| Dépendance | Constat [F] | Adaptation [R] |
| --- | --- | --- |
| Noms d'hôtes | Groupe `proxy` codé en dur (`converge-proxy.yml:18`, `converge-route.yml:21`) ; tous les hôtes du groupe reçoivent la configuration | Garder le groupe, mais exiger un seul hôte ou le vérifier |
| Domaines | Aucun dans le code ; `staging_ca_endpoint_domain` vient de l'inventaire | — |
| Chemins du registre | `registry_path` est relatif à `playbook_dir` (`defaults/main.yml:24`), donc le registre doit vivre dans le même dépôt que les playbooks. Il est surchargeable par l'inventaire (fait par `tests/run_tests.sh:213`) | Le rendre explicite par infrastructure |
| Staging / production | `validate_registry.py:24-27` et la CI codent en dur les deux répertoires ; `caddy_tls_mode` lié à l'environnement | Paramétrer |
| Variables Lavallée | Seulement l'e-mail ACME et le domaine de la CA, tous deux dans l'inventaire | — |
| Topologie réseau | Aucune hypothèse dans le code | — |
| Conventions Git | Le préflight suppose que le registre est dans un dépôt Git ; aucune règle de branche | — |
| Journal | Chemin commun `~/.reverse_proxy_deployment.log` sans identifiant d'infrastructure (`defaults/main.yml:28`) | Ajouter un identifiant d'infrastructure |

**Risque de mauvaise cible, critique** [I] :

- Le registre et l'inventaire sont choisis indépendamment (le registre par la disposition du dépôt, le proxy par `-i`).
- Le seul garde-fou est `environment_name`, et Ranrupt comme Lavallée auront une « production ».
- Le nettoyage des orphelins (`main.yml:77-90`) supprime tout fichier `managed-by` absent du registre chargé.
- [R] Ajouter un identifiant d'infrastructure, déclaré à la fois dans l'inventaire et dans le registre, et écrit dans l'en-tête des fichiers Caddy. Toute différence doit provoquer un échec avant action, et un fichier géré d'une autre infrastructure ne doit jamais être traité comme orphelin (RC-CAND-005).

---

## 10. Analyse des tests et des garanties

| Type | Existant [F] |
| --- | --- |
| Unitaires | Aucun |
| Validation des déclarations | Schéma sur les fiches réelles en CI. Asserts testés seulement par `routes: []` (`run_tests.sh:441-449`) ; les unicités ne sont jamais testées en négatif |
| Génération Caddy | Recherche de lignes d'en-tête ; `caddy adapt` sur les redirections (`run_tests.sh:470-560`) ; pas de fichiers de référence |
| Intégration | `run_tests.sh` avec connexion locale, sans `become`, `install.yml` remplacé par un stub, reload simulé (l. 48-74) |
| Convergence | 5 cas ciblés, cas complet, orphelins |
| Rollback | Aucun : le rollback n'existe pas. L'échec de `caddy validate` avec actif inchangé n'est pas testé |
| Idempotence | Les deux playbooks (l. 272-280, 379-386) |
| Non-régression | Aucune sur les données réelles |

| Garantie | Statut |
| --- | --- |
| Registre sale : échec avant action | Démontrée |
| Fiche invalide : échec intégral | Démontrée (un seul type d'erreur) |
| Configuration invalide jamais activée | Implémentée, insuffisamment testée |
| Fichiers non gérés préservés | Démontrée pour la convergence complète (l. 416-430) ; contredite si le nom est identique |
| Idempotence sans reload | Démontrée |
| Unicités | Implémentées, jamais testées en négatif |
| Fiches réelles valides pour Caddy | Absente |
| Mode `--check` | Seulement documentée, en réalité cassée |
| Journal des échecs | Seulement documentée |
| Rollback après échec du reload | Absente |
| Installation réelle | Implémentée, non testée |

**À préserver ou introduire avant toute refactorisation** [R] :

1. Des fichiers de référence : la sortie actuelle des fichiers Caddy pour les 16 fiches réelles, puis `caddy validate` sur chaque environnement. C'est le critère d'équivalence de la migration Lavallée.
2. Un test négatif par invariant de validation.
3. Un test d'échec de `caddy validate` (domaine dupliqué) qui vérifie que l'actif reste inchangé.
4. Des tests unitaires de la future normalisation.
5. La conservation intégrale de `run_tests.sh` et de `check_become.py`.

---

## 11. Divergences entre documentation et implémentation

| # | Documentation | Implémentation ou données [F] |
| --- | --- | --- |
| 1 | `MIGRATION-NOTES.md:35` : VM proxy en `.96`/`.95` (et une mention `.93`, l. 47) | `inventories/staging/hosts.yml:11` `.14` ; `inventories/production/hosts.yml:11` `.25` |
| 2 | Commentaire `registry/production/lavallee-website.yml:3` : backend `.58` | l. 17 : `192.168.1.14`, soit l'IP de la VM proxy staging |
| 3 | `CLAUDE.md:45` et `MIGRATION-NOTES.md:62-65` : ne pas créer 4 fiches de production | Les fiches existent, avec des IP différentes des valeurs provisoires notées (`.70`, `.71`, `.85`), sans trace de confirmation |
| 4 | `registry/production/keycloak.yml:4-5` : `.76` marqué TODO ; `facturier.yml:9-10` : `.58` | `.24` (l. 20) et `.17` (l. 25) |
| 5 | `README.md:186,201` : `http://…/root.crt` | `Caddyfile.j2:15` : site sans schéma, donc HTTPS [H] ; le test utilise `https://` (`run_tests.sh`, section root.crt) |
| 6 | 04E l. 723 : fichier non géré jamais touché | La convergence complète écrase un nom attendu |
| 7 | 04E l. 725 : présent/absent déterminé par les lignes `route-id` de l'en-tête | Déterminé par le registre seul |
| 8 | `README.md:89-91` : `git rm` puis `converge-route.yml` | Échec « sélection ambiguë » |
| 9 | 04E l. 578 : les asserts contrôlent les types et les champs applicatifs | Ils ne le font pas |
| 10 | 04E l. 342 : `path` facultatif, défaut `/` | Obligatoire de fait |
| 11 | 04E l. 835 : journal des succès et des échecs | Succès seulement |
| 12 | 04E l. 821 : `--check` utilisable | Non fonctionnel |
| 13 | 04E l. 754 et RISK-001 : le rôle initialise la CA | Délégué à Caddy |
| 14 | 04E l. 902 : Caddy 2.8.4 | Version non épinglée (`install.yml:65-70`) |
| 15 | `CLAUDE.md:25` : aucun fichier persistant hors fichiers Caddy | `conf.d.previous/` |
| 16 | `CLAUDE.md:41-56` et les README de sous-répertoires : dépôt vide | Code complet |

Aucun secret n'a été observé ; seul un e-mail de contact ACME figure dans l'inventaire.

---

## 12. Matrice de conservation et de refactorisation

| Composant | Catégorie | Justification |
| --- | --- | --- |
| `candidate_build`, `candidate_validate`, `candidate_apply`, handler | CONSERVER | Robustes, génériques, testés |
| `preflight.yml` | ADAPTER | Étendre le périmètre (inventaire des backends) et ajouter l'identifiant d'infrastructure |
| En-tête et nommage des fichiers Caddy | CONSERVER / ADAPTER | Ajouter l'infrastructure et la référence du backend |
| Nettoyage des orphelins (`main.yml`) | ADAPTER | Garde d'infrastructure ; ne pas écraser un fichier non géré |
| `registry_load.yml` | REFACTORISER | Dédoublé avec le schéma, sans types ni normalisation |
| Schéma JSON | REFACTORISER | Il suivra le nouveau modèle |
| `fragment.caddy.j2` | ADAPTER | Défaut de `path`, IPv6, `frontend_protocol` |
| `converge_route.yml` | À ARBITRER | Clé de ciblage, retrait d'une fiche supprimée, impact de RP-10 |
| Paramètre `environment` de `converge-route.yml` | À ARBITRER | Double de l'inventaire, ou garde utile ? |
| `install.yml` + `Caddyfile.j2` | ADAPTER | Reload absent, hors transaction, version non épinglée |
| `deployment_log.yml` | ADAPTER | Ordre par rapport au reload, échecs, infrastructure |
| `backend_id` | SUPPRIMER | Aucun lecteur dans le dépôt (§ 4) |
| `handler` | À ARBITRER | Dérivable, mais rend l'intention explicite |
| `frontend_protocol` | À ARBITRER | Inopérant aujourd'hui |
| `conf.d.previous/` | À ARBITRER | Base d'un rollback, ou à supprimer |
| Couche de normalisation | CRÉER (option) | RC-CAND-001 |
| Inventaire des backends | CRÉER | RP-10 [V] |
| Identifiant d'infrastructure | CRÉER | § 9 |
| Tests de référence et tests négatifs | CRÉER | § 10 |
| `run_tests.sh`, `check_become.py` | CONSERVER | Base de non-régression |
| `validate_registry.py` | EXTRAIRE | Pour en faire la validation unique |
| `CLAUDE.md`, README de sous-répertoires | ADAPTER | Périmés (révision hors de cette mission) |

---

## 13. Risques techniques

| ID | Risque | Gravité [I] |
| --- | --- | --- |
| RT-01 | Registre d'une infrastructure appliqué au proxy d'une autre, avec suppression des fichiers Caddy gérés | Critique |
| RT-02 | Changement de backend non propagé par `converge-route.yml` | Élevée |
| RT-03 | Migration Lavallée non équivalente, faute de fichiers de référence | Élevée |
| RT-04 | Modification non commitée de l'inventaire des backends déployée hors préflight | Élevée |
| RT-05 | Données de production incertaines (§ 11, n° 1 à 4) | Élevée |
| RT-06 | Changement du `Caddyfile` jamais chargé (pas de reload) | Moyenne |
| RT-07 | Reload en échec journalisé comme un succès, sans rollback | Moyenne |
| RT-08 | Faute de frappe dans un champ optionnel ignorée à l'exécution | Moyenne |
| RT-09 | Normalisation écrite en Jinja, donc non testable | Moyenne |
| RT-10 | Montée de version de Caddy non maîtrisée | Faible à moyenne |

---

## 14. Décisions architecturales candidates

### RC-CAND-001 — Couche de normalisation entre le modèle de déclaration et le moteur

- **Contexte :** RP-01 [V] veut une syntaxe unique et simple, sans préjuger du modèle interne.
- **Problème identifié :** il n'existe aucun modèle interne : la génération et le ciblage lisent les données brutes.
- **Éléments de preuve dans le dépôt :** `registry_load.yml:214` ; `fragment.caddy.j2:18-35` ; `converge_route.yml:51-75` ; `candidate_build.yml:21-28`.
- **Options envisageables :** (a) normaliser vers la forme canonique actuelle ; (b) réécrire la génération pour lire directement la nouvelle syntaxe ; (c) définir un nouveau modèle canonique et adapter la génération.
- **Avantages et inconvénients :** (a) préserve le moteur et ses tests, mais garde 3 niveaux en interne ; (b) supprime une couche mais modifie le code testé ; (c) est plus propre mais plus coûteux.
- **Impact sur l'existant :** (a) touche `registry_load` et ajoute une étape.
- **Impact sur Ranrupt :** syntaxe courte dès le départ.
- **Impact sur Lavallée :** migration vérifiable par comparaison des fichiers générés.
- **Risques :** RT-09 ; tentation d'accepter aussi l'ancienne syntaxe.
- **Recommandation argumentée :** (a), en Python, avec la forme canonique non acceptée comme syntaxe d'entrée.
- **Dépendances envers d'autres décisions :** 002, 003, 007.
- **Statut :** À arbitrer.

### RC-CAND-002 — Forme du nouveau modèle de déclaration

- **Contexte :** 12 services sur 20 se réduisent à un domaine et une destination.
- **Problème identifié :** l'exemple de RP-10 (`backend:` au niveau de la fiche) ne couvre ni les routes multiples, ni les redirections, ni les ports multiples.
- **Éléments de preuve dans le dépôt :** `facturier.yml`, `nextcloud.yml`, `matrix-*.yml`.
- **Options envisageables :** (a) fiche minimale `domain` + `backend` avec des extensions facultatives (`routes`, `listen`) ; (b) toujours une liste de routes ; (c) une fiche par couple domaine:port.
- **Avantages et inconvénients :** (a) cas simple trivial, mais deux formes valides pour une même fiche ; (b) régulière mais verbeuse ; (c) plate, mais Matrix tient en deux fiches.
- **Impact sur l'existant :** réécriture des 16 fiches.
- **Impact sur Ranrupt :** fiches de 2 à 3 lignes.
- **Impact sur Lavallée :** migration mécanique.
- **Risques :** ambiguïté des défauts ; identifiants dérivés instables.
- **Recommandation argumentée :** (a), avec des défauts documentés (443, `https`, `/`) et des identifiants dérivés de façon déterministe.
- **Dépendances envers d'autres décisions :** 001, 003, 009.
- **Statut :** À arbitrer.

### RC-CAND-003 — Contrat de l'inventaire des backends

- **Contexte :** RP-10 [V].
- **Problème identifié :** emplacement, granularité et références ne sont pas définis.
- **Éléments de preuve dans le dépôt :** `registry_load.yml:35-39` ; `preflight.yml:60` ; `fragment.caddy.j2:28`.
- **Options envisageables :** emplacement dans `registry/<env>/backends/` ou dans un fichier hors du répertoire des fiches. Granularité : hôte+port, ou hôtes et services séparés. Référence au niveau de la fiche ou de la route.
- **Avantages et inconvénients :** le niveau « hôtes » limite les doublons d'IP mais deviendra inutile avec le DNS ; la référence par route couvre Facturier.
- **Impact sur l'existant :** préflight, chargement, en-tête.
- **Impact sur Ranrupt :** inventaire propre à Ranrupt.
- **Impact sur Lavallée :** extraction des 24 destinations.
- **Risques :** RT-02, RT-04.
- **Recommandation argumentée :** un inventaire par environnement sous le périmètre du préflight, avec une granularité hôte+port, une référence possible par route, et un échec si la référence est absente.
- **Dépendances envers d'autres décisions :** 004, 005.
- **Statut :** À arbitrer.

### RC-CAND-004 — Clé de la convergence ciblée

- **Contexte :** le ciblage est adressé par `domain + service_id + route_id`.
- **Problème identifié :** `route_id` n'influe pas sur l'action ; une fiche supprimée ne peut pas être retirée ; RP-10 crée des dépendances entre fiches.
- **Éléments de preuve dans le dépôt :** `converge_route.yml:115-146` ; `registry_load.yml:227-234`.
- **Options envisageables :** (a) cibler par domaine ; (b) cibler par backend ; (c) supprimer le ciblage et ne garder que `converge-proxy.yml` ; (d) garder l'existant.
- **Avantages et inconvénients :** (c) est le plus simple et sans dérive possible, mais régénère tout. Le coût réel est faible : seuls les fichiers qui changent déclenchent un reload.
- **Impact sur l'existant :** remet en cause ARCH-CAND-023 de 04E.
- **Impact sur Ranrupt :** une seule commande à apprendre.
- **Impact sur Lavallée :** changement de procédure.
- **Risques :** une fiche invalide bloque tout (RISK-005, déjà le cas).
- **Recommandation argumentée :** évaluer sérieusement (c) ; à défaut, (a) en traitant le cas d'une fiche supprimée.
- **Dépendances envers d'autres décisions :** 003.
- **Statut :** À arbitrer.

### RC-CAND-005 — Identifiant d'infrastructure et garde contre une mauvaise cible

- **Contexte :** mutualisation entre Ranrupt et Lavallée.
- **Problème identifié :** RT-01.
- **Éléments de preuve dans le dépôt :** `defaults/main.yml:24` ; `main.yml:77-90` ; `converge_route.yml:32-43`.
- **Options envisageables :** (a) identifiant dans l'inventaire et dans le registre, plus une ligne d'en-tête ; (b) dépôts séparés uniquement ; (c) les deux.
- **Avantages et inconvénients :** (a) contrôle exécutable ; (b) repose sur la discipline.
- **Impact sur l'existant :** une ligne d'en-tête supplémentaire, donc une régénération unique des fichiers Caddy.
- **Impact sur Ranrupt :** protection dès le départ.
- **Impact sur Lavallée :** migration de l'en-tête.
- **Risques :** les fichiers sans cette ligne pendant la transition.
- **Recommandation argumentée :** (a), quelle que soit l'organisation des dépôts.
- **Dépendances envers d'autres décisions :** aucune.
- **Statut :** À arbitrer.

### RC-CAND-006 — Sort de `frontend_protocol`

- **Contexte :** le champ est obligatoire mais sans effet.
- **Problème identifié :** il laisse croire à un support du HTTP clair.
- **Éléments de preuve dans le dépôt :** `fragment.caddy.j2:8,18` ; 0 usage de `http`.
- **Options envisageables :** supprimer le champ ; le rendre effectif (préfixe `http://`) ; le garder en option.
- **Avantages et inconvénients :** la suppression simplifie ; le rendre effectif ajoute un cas de test.
- **Impact sur l'existant :** schéma, asserts, en-tête.
- **Impact sur Ranrupt :** aucun besoin identifié.
- **Impact sur Lavallée :** aucun.
- **Risques :** un besoin futur de HTTP en clair.
- **Recommandation argumentée :** le supprimer du modèle d'entrée, quitte à le réintroduire plus tard par une option explicite et testée.
- **Dépendances envers d'autres décisions :** 002.
- **Statut :** À arbitrer.

### RC-CAND-007 — Validation unique partagée entre la CI et l'exécution

- **Contexte :** validation dédoublée entre schéma et asserts.
- **Problème identifié :** aucune des deux couches ne voit l'ensemble (§ 4).
- **Éléments de preuve dans le dépôt :** `registry_load.yml:61-210` ; `schemas/validate_registry.py`.
- **Options envisageables :** (a) un module Python unique (schéma, invariants, normalisation) appelé par la CI et par le rôle ; (b) le statu quo, complété.
- **Avantages et inconvénients :** (a) une seule source et des tests unitaires, mais une dépendance Python sur le contrôleur (déjà requise par Ansible) ; (b) aucun changement de pile.
- **Impact sur l'existant :** remplace environ 180 lignes d'asserts.
- **Impact sur Ranrupt / Lavallée :** neutre.
- **Risques :** jsonschema doit être installé sur le contrôleur.
- **Recommandation argumentée :** (a).
- **Dépendances envers d'autres décisions :** 001.
- **Statut :** À arbitrer.

### RC-CAND-008 — Statut de 04E et de `CLAUDE.md`

- **Contexte :** `CLAUDE.md:12` impose 04E comme « seule source de vérité ».
- **Problème identifié :** RP-01 et RP-10 dévient de 04E ; un agent appliquant `CLAUDE.md` devra s'arrêter à chaque pas.
- **Éléments de preuve dans le dépôt :** `CLAUDE.md:10-19,35-39`.
- **Options envisageables :** réviser `CLAUDE.md` avant RC-LOT-02 ; produire un 04F ; maintenir le statu quo.
- **Avantages et inconvénients :** une révision préalable évite des arbitrages en cascade.
- **Impact sur l'existant :** documentation uniquement.
- **Impact sur Ranrupt / Lavallée :** aucun impact technique.
- **Risques :** une documentation contradictoire.
- **Recommandation argumentée :** réviser `CLAUDE.md` en début de RC-LOT-02, après validation de ce rapport.
- **Dépendances envers d'autres décisions :** toutes.
- **Statut :** À arbitrer.

### RC-CAND-009 — Stabilité des noms de fichiers Caddy lors de la migration Lavallée

- **Contexte :** l'identité d'un fichier Caddy est `<project>__<service>`.
- **Problème identifié :** des identifiants dérivés différents renommeraient tous les fichiers.
- **Éléments de preuve dans le dépôt :** `fragment_render.yml:45` ; `main.yml:77-90`.
- **Options envisageables :** (a) dériver les noms de sorte que les fichiers actuels restent identiques (`web` pour 443) ; (b) accepter un renommage unique, absorbé par une convergence complète en une transaction.
- **Avantages et inconvénients :** (a) des fichiers de référence comparables à l'octet près ; (b) plus libre, mais un diff moins lisible.
- **Impact sur l'existant :** migration.
- **Impact sur Ranrupt :** aucun.
- **Impact sur Lavallée :** direct.
- **Risques :** une convergence ciblée pendant la transition.
- **Recommandation argumentée :** (a) si la dérivation le permet ; sinon (b), mais uniquement par convergence complète.
- **Dépendances envers d'autres décisions :** 002, 004.
- **Statut :** À arbitrer.

### RC-CAND-010 — Fichier principal Caddy, reload et rollback

- **Contexte :** le `Caddyfile` est hors de la transaction.
- **Problème identifié :** RT-06 et RT-07.
- **Éléments de preuve dans le dépôt :** `install.yml:91-99` ; `main.yml:106` ; `candidate_apply.yml:63-77`.
- **Options envisageables :** inclure le `Caddyfile` dans le diff et la notification de reload ; vérifier le reload et rétablir `conf.d.previous` en cas d'échec ; écrire le journal après le reload.
- **Avantages et inconvénients :** un vrai rollback, en échange de quelques tâches de plus.
- **Impact sur l'existant :** `install.yml`, `candidate_apply.yml`, handler.
- **Impact sur Ranrupt / Lavallée :** neutre.
- **Risques :** un rollback mal testé.
- **Recommandation argumentée :** au minimum une notification de reload sur changement du `Caddyfile` et un journal écrit après le reload ; rollback à arbitrer.
- **Dépendances envers d'autres décisions :** aucune.
- **Statut :** À arbitrer.

**Décisions validées remises en question :** aucune réouverture n'est demandée. [I] L'exemple de RP-10 doit cependant être étendu au niveau de la route (RC-CAND-002/003). Le domaine `ranrupt.lavallee.tech` mérite confirmation au regard de l'objectif d'indépendance.

---

## 15. Recommandations pour RC-LOT-02

1. Obtenir les arbitrages de RC-CAND-001 à 010, en priorité 005, 004 et 003.
2. Faire confirmer les données d'infrastructure (§ 11, n° 1 à 4) avant toute exécution en production.
3. Écrire **d'abord** les tests de référence et les tests négatifs (§ 10), sur le code actuel inchangé.
4. Concevoir ensuite le nouveau modèle, puis la normalisation et sa batterie de tests unitaires.
5. Ne toucher à `candidate_*` qu'en cas de besoin démontré.
6. Faire réviser `CLAUDE.md` en préalable (RC-CAND-008).

---

## 16. Limites de l'audit

- **Pas d'historique Git** dans l'archive : les motivations sont reconstituées depuis 04E, 06B et les commentaires du code.
- **Exécuté**, uniquement sur une copie et en lecture seule :
  - validation par le schéma des 16 fiches (0 erreur) ;
  - rendu Jinja2 du template de fichier Caddy pour les 16 fiches, avec les réglages d'Ansible (`trim_blocks`, variables strictes) ;
  - test du défaut de `path` (échec confirmé) ;
  - test de `diff -rq -I` ;
  - statistiques sur le registre.
- **Non exécuté** : Ansible, ansible-lint, yamllint et Caddy sont absents, il n'y a pas de réseau pour les installer et le démon Docker est indisponible. Ni `run_tests.sh` ni `caddy validate` n'ont tourné.
- **Hypothèses sur Caddy à confirmer** par `caddy adapt` : HTTPS automatique d'un site sans schéma (endpoint `root.crt`, `frontend_protocol`), tri des blocs `handle`, résolution DNS des hôtes amont au moment de la connexion.
- **Pas de lien avec le dépôt source** `devops_staging_prod_infra` : les valeurs de production ne peuvent pas être recoupées.

Conformément au § 10 de la mission, RC-LOT-02 n'a pas été commencé ; la poursuite des travaux est suspendue à la validation de ce rapport.
