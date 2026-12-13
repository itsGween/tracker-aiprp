# Progression du projet

Document de suivi interne (équipe Gween + assistant), pas destiné à la doc publique finale — mais
gardé dans le dépôt comme trace du cheminement réel, utile pour l'entrevue et pour reprendre le
travail après une pause. Mis à jour au fil des phases.

## Programme de finalisation (depuis le 31 octobre 2026)

Ce programme en 8 phases fait suite à l'audit du 6 octobre. Sa numérotation est distincte de celle
de l'historique, plus bas dans ce document.

### État des phases

- [x] **Phase 1** — Stabiliser l'application : terminée, fusionnée dans `main`, publiée et vérifiée
  à l'écran. Deux contrôles mineurs n'ont pas été faits : l'encadré jaune et le lien d'évitement
  dans l'application publiée.
- [x] **Phase 2** — Flux 3 (approbation des prorogations), améliorations des flux 1 et 2 : terminée
  le 1er novembre, testée et fusionnée dans `main`.
- [ ] **Phase 3** — Sécurité (rôles Agent AIPRP et Gestionnaire AIPRP) : **reportée le 12 déc.**
  dans un futur environnement (voir « Clôture avant la suspension »).
- [ ] **Phase 4** — ALM (solution dépaquetée, déploiement, GitHub Actions). Le fichier de paramètres
  de déploiement doit fournir les valeurs de `gk_ApprobateurProrogation` et `gk_DestinataireRappels`.
- [ ] **Phase 5** — Accessibilité (axe-core étendu, tests manuels).
- [ ] **Phase 6** — Documentation professionnelle, MkDocs, v1.0.0, typographie française de
  l'interface (espace avant les deux-points : « Statut : », à vérifier dans tous les textes FR).
- [ ] **Phase 7** — Ménage de l'environnement, accents des données de démo et de leur script,
  script de rafraîchissement des dates par rapport à la date du jour, qui devra aussi remettre
  `gk_daterappel` à vide. Supprimer la demande de test A-2026-01022 (« TEST FLUX 1 ») et les anciens
  cartons de rappel en double.
- [—] **Phase 8** — Ajout au portfolio gweenkangah.pro : **retirée le 4 novembre**. Gween mettra
  elle-même le projet sur son site plus tard. Le dépôt GitHub reste la vitrine complète du projet.

### Échéance de l'environnement : 15 décembre 2026

L'environnement est de type **Développeur, non géré** : Microsoft le suspend le **15 décembre 2026**
et le supprime le 15 janvier 2027. Tout ce qui dépend de lui (captures des portails, vidéo, tests
des rôles, test de redéploiement) doit être fait avant le 15 décembre. Séquence d'urgence acceptée
par Gween le 1er novembre, avant la phase 3 :

- [x] Étape 0 — Vérification dans le centre d'administration (Développeur, Géré : Non).
- [x] Étape 1 — Sauvegarde : solution dépaquetée, données de démo, paramètres de déploiement
  (`e42ec6c`). Revérifiée le 2 novembre : nouvel export identique (53 fichiers sur 53, 15 demandes,
  39 activités).
- [~] Étape 2 — Captures et vidéo : 01 à 07 et 09 à 16 faites le 2 novembre, GIF de secours
  enregistré. Restent 08, 17 à 19 (phase 3), la vidéo commentée et les captures à refaire.
- [x] Étape 3 — Mode démo sans Dataverse évalué le 2 novembre : environ 2 jours, services générés
  remplacés par des services démo, données de `data/demo/` décalées sur la date du jour. Accepté,
  codé du 11 au 19 décembre.
- [ ] Étape 4 — `docs/installation.md`, test réel du redéploiement, options pour garder un
  environnement (géré, essai, bac à sable), coûts et licences.
- [x] Étape 5 — Calendrier fixé par Gween le 2 novembre (liste ci-dessous). La phase 3 suit
  l'étape 4.

### Reste à faire avant le 15 décembre 2026 (par priorité)

Liste établie le 2 novembre 2026. Les dates à partir de la phase 3 sont celles demandées par Gween
le 2 novembre, avec une marge de sécurité avant le 15 décembre ; à reprendre telles quelles dans le
calendrier de l'étape 5.

- [x] **2 nov.** — Étape 3 : évaluation du mode démo présentée et acceptée (voir les décisions).
- [x] **3 nov.** — Étape A : vérification des identifiants, fusion de `phase-4/alm-sauvegarde`
  dans `main` (`c7daf00`), feuille de route du README à jour (`263bd29`), push, contrôle du dépôt
  public.
- [—] **4 nov.** — Étape B (portfolio) : **annulée**. Le travail fait le 3 nov. (branche
  `feat/suivi-aiprp-etude-de-cas` de `itsGween/portfolio`, jamais fusionnée) a été retiré : branche
  supprimée sur GitHub et en local, clone `Desktop\portfolio` supprimé, enregistrements GitHub des
  deux aperçus supprimés. gweenkangah.pro est resté sur `bcadc6a`, avec l'ancienne carte. Le README
  du profil GitHub n'a pas été touché. Les deux déploiements d'aperçu Vercel sont à supprimer par
  Gween (connexion requise) ; le 4 nov., ils répondaient encore (302 vers la connexion Vercel).
  Copie du texte de l'étude de cas (`case-studies.ts.txt`) dans le OneDrive de Gween
  (`Sauvegardes\SuiviAIPRP`).
- [ ] **À planifier** — `docs/portfolio-etude-de-cas.md` devient une étude de cas complète dans le
  dépôt, en français et en anglais, avec les captures de `docs/images/`, sans renvoi vers le site.
  Le texte préparé pour le portfolio (problème, rôle, solution, défis, résultats) sert de base.
- [ ] **13 nov.** — Étape 4 : écrire `docs/installation.md`, puis tester réellement le
  redéploiement de la solution et des données dans un autre environnement (`Import-DonneesDemo.ps1
  -Importer` n'a encore jamais tourné pour de vrai). Ce test doit être fait tant que l'environnement
  source existe, pour pouvoir comparer.
- [x] **2 nov.** — Étape 5 : calendrier fixé par Gween (dates de cette liste).
- [—] **1er déc.** — Phase 3 (plug-in C#, sécurité de colonne sur `gk_dateecheance`, rôles,
  compte `agent.test`, ADR 0005), avec les captures 08 et 17 pendant les tests, 18 et 19 à la fin
  (méthode dans `docs/captures.md`). **Non faite ; reportée le 12 déc.** dans un futur
  environnement, avec les captures 08 et 17 à 19 (voir « Clôture avant la suspension »).
- [x] **3 déc. → fait le 12 déc.** — Ménage des données nécessaire aux captures : A-2026-01021,
  A-2026-01022, leurs 11 activités et l'activité orpheline ACT-01037 archivées puis supprimées
  (voir « Clôture avant la suspension »). Restent pour plus tard : cartons d'approbation en
  double, courriels en `example.com`, dates rafraîchies (phase 7).
- [x] **5 déc. → fait le 12 déc.** — Captures 01, 02, 03, 03b et 06 refaites (somme des tuiles =
  15) ; la 14 est gardée (historique limité à 28 jours).
- [x] **8 déc. → fait le 12 déc.** — Vidéo : enregistrée par l'assistant (ffmpeg, fenêtre Chrome
  seulement), muette et sans sous-titres, 2 min 45, sans GitHub ; script FR et EN dans
  `docs/video-script.md` et en PDF dans OneDrive. YouTube « non répertoriée » à décider par Gween.
- [x] **10 déc. → 12 déc.** — Dernier export de la solution et des données, comparaison avec le
  dépôt, copie des fichiers hors Git dans OneDrive : fait le 12 déc. avant le ménage, puis **export
  final le 12 déc. au soir** (étape 6 avancée). Vérification du redéploiement impossible :
  l'environnement d'essai a disparu (le redéploiement reste prouvé par le test du 8 nov.).
- [ ] **Du 11 au 19 déc.** — Mode démo autonome (ADR 0006) : construit et documenté (commande de
  build, hébergement statique possible), **sans déploiement sur Vercel**. Gween le déploiera
  elle-même.
- [ ] **Sans échéance stricte** — Phases 4 à 7. Les parties qui
  utilisent un environnement (déploiement de la phase 4) dépendront de l'option retenue à l'étape 4.

Pièges notés pendant les étapes 1 et 2 :

- Dépaqueté en non géré seul, l'export montre une dépendance manquante `systemuser` (solution
  `msdyn_PowerAdminSettingsEmail`) que le dépaquetage `Both` ne montre pas. À surveiller lors du test
  de redéploiement de l'étape 4.
- Dans le nouveau concepteur, déplier une branche active le bouton Enregistrer. Toujours sortir par
  « Précédent » ; la date de modification du flux 3 est restée au 31 oct., 15 h 20.
- Les captures Playwright locales n'ont pas de données (pas d'hôte Power Apps) : les écrans remplis
  se capturent dans l'application publiée.

### Clôture avant la suspension (12 au 14 décembre 2026)

Bilan du 12 déc. : aucune séance entre le 8 nov. et le 12 déc. Les étapes C5 et C6, l'étude de cas,
la phase 3, le ménage du 3 déc., les captures du 5 déc., la vidéo du 8 déc. et le dernier export du
10 déc. n'ont pas été faits aux dates prévues. Plan de clôture fixé par Gween le 12 déc. : dernier
export, fusion, ménage, captures, vidéo, export final et mise à jour des documents avant le 14 déc.
au soir ; mode démo seulement après.

**Environnement d'essai disparu.** Le 12 déc., `pac admin list` et `pac env list` ne montrent plus
« Suivi AIPRP - essai » : il n'a pas été prolongé entre le 1er et le 6 déc. et a expiré vers le
7 déc. La lecture de l'exécution du flux 2 du 9 nov. dans l'essai n'a jamais été faite et est
perdue. L'état de la licence « PowerApps Trial » (expiration le 6 déc.) n'est pas lisible en ligne
de commande : Gween le vérifie dans les centres d'administration.

**Phase 3 reportée** (décision de Gween du 12 déc.) : la sécurité (rôles Agent et Gestionnaire
AIPRP, plug-in C#, sécurité de colonne, compte `agent.test`, ADR 0005) sera faite dans un futur
environnement. On renonce pour l'instant aux captures 08 et 17 à 19. Dans la vidéo et la
documentation, la séparation des tâches est présentée comme conçue et testée par les flux, mais
sans rôles de sécurité.

**1. Dernier export de sécurité (12 déc., avant le ménage)** — `out/export-2026-12-12/`

| Élément | Résultat |
|---|---|
| Solution non gérée et gérée | 53 fichiers dépaquetés ; 51 identiques au 8 nov. ; `Other/Solution.xml` et `Other/Customizations.xml` ne diffèrent que par la version de la plateforme Dataverse (9.2.26104 → 9.2.26113, mise à jour Microsoft). Écarts avec `src/solution` : fins de ligne seulement |
| Données de démo | 15 demandes, 39 activités, identiques octet pour octet à `data/demo/` et à l'export de l'essai du 8 nov. |
| OneDrive | `export-2026-12-12\` (zip et `donnees\`) et `essai-2026-11-08\` (export de l'essai, journaux d'import et de simulation, empreinte de `power.config.json`), vérifiés par empreinte |

**2. Fusion** : `phase-4/redeploiement` fusionnée dans `main` (`c10319e`) et poussée.

**3. Ménage (12 déc., option B approuvée par Gween)**

- Archive avant suppression : `out/archive-tests-2026-12-12/archive-tests-2026-12-12.json`
  (46 256 octets) : 2 demandes et 12 activités avec tous leurs champs et leurs valeurs formatées.
  Toute adresse courriel est remplacée par `masque@example.com` (contrôle : aucune autre adresse).
  Copie dans `OneDrive\Sauvegardes\SuiviAIPRP\archive-tests-2026-12-12\`, empreinte identique.
  Ce sont les preuves des tests du flux 1 (A-2026-01022, `ACT-01052` « = no ») et du flux 3
  (A-2026-01021, rejets et approbation, `ACT-01046` à `ACT-01051`).
- Supprimées par l'API Web, en visant chaque ligne par son numéro, après contrôle que chacune
  existait une seule fois : les 11 activités des deux demandes (`ACT-01041` à `ACT-01043`,
  `ACT-01045` à `ACT-01052`) et l'activité orpheline `ACT-01037` (création du 28 sept., sans
  demande), puis A-2026-01021 et A-2026-01022. La relation demande-activité est en `RemoveLink` :
  d'où l'ordre activités d'abord, avec contrôle qu'aucune activité ne restait avant chaque demande.
- Vérification : **15 demandes, 39 activités, 0 activité sans demande**. Nouvel export
  (`out/export-2026-12-12/donnees-apres-menage/`) identique octet pour octet à `data/demo/`.
- Reportés : cartons d'approbation en double (phase 7).

**4. Captures (12 déc.)** — 01, 02, 03, 03b et 06 refaites dans l'application publiée, depuis
Chrome (extension Claude in Chrome) : somme des tuiles = 15, courriel fictif de A-2026-01003 masqué
sur l'image, pointeur effacé, pas de barre d'adresse. L'écran ne montrant pas toute la page à
100 %, l'application a été affichée à 80 % (72 % pour la liste) en réduisant son cadre. La **14**
est gardée telle quelle : l'historique de Power Automate ne garde que 28 jours, les passages du
1er nov. n'y sont plus. Power Automate a présenté un sélecteur de compte : non touché, passage par
la page Flux de Power Apps. README FR et EN corrigés : les rôles de sécurité ne sont plus présentés
comme existants. Commit `10c3687`. Méthode dans `docs/captures.md`.

**5. Vidéo (12 déc.)** — ffmpeg 9.1 installé avec winget (accord de Gween). Premier essai avec
gdigrab sur la fenêtre Chrome : image noire. Gween désactive l'accélération matérielle de Chrome ;
gdigrab reste noir, mais la source **`gfxcapture`** (Windows.Graphics.Capture, ciblée sur la
fenêtre Chrome, jamais tout l'écran, curseur système masqué) fonctionne : l'assistant enregistre
lui-même le soir du 12 déc.

- Quatre prises. La première a perdu ses 50 dernières secondes à l'arrêt de ffmpeg (fichier
  récupéré sur 283 s) et ne montrait pas les pages ouvertes dans un onglet en arrière-plan
  (gfxcapture filme l'onglet visible) : tables, flux et GitHub refilmés dans l'onglet visible, avec
  une durée fixe (`-t`) pour une fermeture propre.
- Demande « Démo vidéo » créée pendant l'enregistrement : A-2026-01023, échéance 2027-01-11 ;
  le flux 1 s'exécute à 19 h 17 et écrit `ACT-01054` « Envoi de courriel désactivé
  (variable d'environnement gk_EnvoiCourrielActif = no). ». Archive avant suppression :
  `out/archive-demo-video-2026-12-12/archive-demo-video-2026-12-12.json` (1 demande, 2 activités,
  10 287 octets, aucune adresse réelle), copie OneDrive identique.
- Première version (3 min 30, sous-titres FR incrustés, partie GitHub) livrée, puis modifiée à la
  demande de Gween : **vidéo finale muette, sans sous-titres et sans GitHub**, 2 min 45
  (13 segments recadrés dans la page, captures 14, 15 et 16 en zoom lent, fondu final). Le lien
  d'évitement, coupé par le recadrage dans la première version, est visible de 1:33 à 1:39.
- Vérification image par image (une image par seconde, 165 images) : aucune adresse courriel réelle
  (seulement `demo.video@example.com` et `@exemple-fictif.ca`), aucun identifiant, aucune
  notification, aucun panneau « Références de connexion ». Le nom de la propriétaire du flux 1
  apparaît sur la page du flux.
- `docs/video-script.md` réécrit sur le minutage réel : pour chaque partie, minutage, écran, texte à
  dire en FR et en EN (contenu des anciens sous-titres, enrichi), mention des tests du 1er nov. pour
  les captures 14 à 16, conclusion orale qui remplace GitHub. PDF de présentation (paysage, FR et EN
  côte à côte) : `OneDrive\Sauvegardes\SuiviAIPRP\video\suivi-aiprp-demo-script.pdf`.
- OneDrive `video\` : `suivi-aiprp-demo.mp4` (final) et `suivi-aiprp-demo-script.pdf` ; la première
  version, sa variante sous-titrée et les `.srt` FR et EN sont rangés dans `anciennes-versions\`.

**6. Clôture (avancée au 12 déc. au soir, à la demande de Gween)**

- Jeton Dataverse : sa validité se lit dans le cache, en UTC (`expiresOn`). Le jeton annoncé
  « jusqu'à 20 h 40 » expirait en fait à 19 h 40, heure de Montréal (00 h 40 UTC). La suppression
  lancée vers 19 h 55 a demandé une nouvelle connexion avant tout changement ; arrêtée, puis
  reprise après la reconnexion de Gween (fenêtre PowerShell séparée), à 20 h 11.
- Suppression, avec l'accord de Gween : `ACT-01053`, `ACT-01054`, puis A-2026-01023, chacune
  visée par son identifiant après contrôle des numéros. Vérification : **15 demandes,
  39 activités, 0 activité sans demande**.
- Export final dans `out/export-2026-12-12-final/` :

| Élément | Résultat |
|---|---|
| Solution non gérée et gérée | 53 fichiers dépaquetés, **tous identiques** à l'export du 12 déc. avant le ménage |
| Données de démo | 15 demandes, 39 activités, `demandes.json` et `activites.json` **identiques octet pour octet** à `data/demo/` |
| OneDrive | `export-2026-12-12-final\` (deux zip et `donnees\`), vérifié par empreinte |

- Mise à jour de ce fichier et de `reprise.md`, PDF de reprise daté du 12 déc. régénéré dans
  OneDrive, fusion de `cloture/avant-suspension` dans `main` et push.
- Mode démo ensuite, sur un prompt séparé de Gween.

### Fichiers hors de Git, à garder dans OneDrive

Copiés par Gween dans un dossier privé de son OneDrive le 2 novembre.

| Fichier | Contenu |
|---|---|
| `out/solution/SuiviAIPRP.zip` et `SuiviAIPRP_managed.zip` | Exports de la solution du 2 nov. (identiques à un nouvel export du même jour) |
| `deploy/settings.dev.json` | Paramètres de déploiement avec les valeurs actuelles des variables (comptes réels) |
| `scripts/.env` | URL de l'organisation, locataire et ID de l'environnement |
| `app/power.config.json` | ID de l'application et de l'environnement de la code app |
| `app/.power/` | Schémas générés, nécessaires au build (voir le piège de la phase 1) |
| `docs/audit.md` | Feuille de route de la finalisation, volontairement non commitée |
| `demo-suivi-aiprp-2026-11-02.gif` (dossier Téléchargements) | Démonstration de secours sans son |
| `out/export-2026-12-12-final/` (zip et `donnees/`) | Export final du 12 déc. au soir (`export-2026-12-12-final\`) |
| `out/video/suivi-aiprp-demo.mp4` et `suivi-aiprp-demo-script.pdf` | Vidéo finale et script de présentation (`video\`, anciennes versions dans `video\anciennes-versions\`) |
| `out/archive-*-2026-12-12/` | Archives JSON des lignes supprimées le 12 déc. (tests et « Démo vidéo ») |

La liste complète, avec les dossiers OneDrive, est dans la section 9 de [`reprise.md`](reprise.md).

### Routine de fin de phase (depuis le 2 novembre 2026, 7 points depuis le 4 novembre)

À appliquer à la fin de chaque phase ou étape importante, dans cet ordre :

1. **Tests** : lint, build, tests unitaires et Playwright doivent passer.
2. **Sauvegarde** : si la solution ou les données ont changé, réexporter (non gérée et gérée),
   dépaqueter dans `src/solution` et comparer avec la sauvegarde précédente. Indiquer à Gween les
   fichiers hors de Git à recopier dans OneDrive (`Sauvegardes\SuiviAIPRP`).
3. **Captures** des nouveautés (lecture seule, aucune adresse courriel ni identifiant, jamais
   d'enregistrement d'un flux), puis mise à jour de `docs/captures.md`.
4. **Documentation** : README FR et EN, documents concernés, ce fichier et
   [`reprise.md`](reprise.md) (document de reprise, avec son PDF dans OneDrive).
5. **GitHub** : commits en Conventional Commits, fusion dans `main`, push.
6. **Déploiement** : si le code de l'application a changé, la republier et vérifier qu'elle s'ouvre.
7. **Résumé** : ce qui est fait, ce qui reste, 3 points à retenir pour les entrevues.

Règles de travail : une branche par phase, plan au début, résumé et 3 points d'entrevue à la fin,
accord de Gween avant de passer à la phase suivante, aucune suppression sans accord explicite.
Ce fichier est mis à jour à la fin de chaque phase et avant toute compaction.

### Résultats de la phase 1

- Dates : les colonnes « date seule » sont traitées comme des jours du calendrier
  (`app/src/utils/dates.ts`) ; le journal affiche l'heure.
- Auteur : `gk_AuteurId` est renseigné via l'API `WhoAmI` (`app/src/utils/auteur.ts`).
- Traductions : textes en dur remplacés par des clés FR/EN.
- Tests : 18 tests unitaires Vitest (fuseau `America/Toronto`) et 12 tests Playwright verts.
- `app/README.md` réécrit, paquet renommé `suivi-aiprp` (version 0.1.0).

Vérification à l'écran (31 octobre) :

| Étape | Résultat |
|---|---|
| Compteurs du tableau de bord | ✅ 3, 7, 1, 2, 1, 2 (avant correction des données) |
| Encadrés | ✅ « En retard (12) » ; encadré jaune non vérifié |
| Échéance de A-2026-01003 | ✅ 2026-09-25, identique à Dataverse |
| Heures du journal | ✅ Affichées, avec le décalage attendu avant correction |
| Auteur | ✅ `ACT-01043` « Test auteur » porte l'auteur Gween Kangah, confirmé dans Dataverse |
| Bascule en anglais | ✅ Titre, menu et libellés ; lien d'évitement non vérifié |

Correction des données appliquée par `scripts/Repair-DonneesDemo.ps1` et relue dans Dataverse :

| Contrôle | Résultat |
|---|---|
| Demande modifiée | 1 : A-2026-01003 revient à « En traitement » |
| Activité ajoutée | 1 : `ACT-01044` |
| Activités déplacées | 37 : aucune à 00:00 UTC, 37 à 16:00 UTC |
| Suppressions | 0 : 16 demandes et 43 activités (41 + `ACT-01043` + `ACT-01044`) |

### Décisions de Gween

| Date | Sujet | Décision |
|---|---|---|
| 31 oct. | Liste des statuts (phase 2) | Retirer « Prorogation demandée » et « Prorogée ». Le premier n'est posé que par le bouton (avec motif et date), le second que par le flux 3. À documenter dans l'ADR 0003, en précisant que le blocage est côté interface et que les rôles de la phase 3 devront le renforcer côté Dataverse |
| 31 oct. | A-2026-01003 | Remettre à « En traitement » par script, avec une entrée au journal |
| 31 oct. | A-2026-01021 | Garder jusqu'à la phase 7, pour les tests de la phase 2 |
| 31 oct. | Activités de démo | Les déplacer à midi et corriger `New-DemoData.ps1`. Rien d'autre ne change dans les 15 demandes |
| 31 oct. | `.power/` (phase 4) | Versionner s'il ne contient ni identifiant ni secret, sinon régénérer dans le pipeline. Constat : aucun identifiant d'environnement, de locataire ou d'application. Option proposée, à confirmer : versionner seulement `dataSourcesInfo.ts` |
| 31 oct. | Plan de la phase 2 | Plan en 8 points approuvé |
| 31 oct. | Rappels du flux 2 | Un seul rappel par échéance, avec la colonne `gk_daterappel` |
| 31 oct. | Approbateur du flux 3 | Variable d'environnement `gk_ApprobateurProrogation`, pour qu'aucun compte réel n'entre dans le dépôt |
| 31 oct. | Tests de la phase 2 | Uniquement sur A-2026-01021 |
| 31 oct. | Section « Demander une prorogation » | Affichée seulement au statut « En traitement » |
| 31 oct. | Entrées du journal contenant « = false » | Données historiques, ne pas les modifier. Corriger seulement le texte du flux 1 pour les prochaines entrées |
| 31 oct. | Ajouts à la phase 7 | Accents dans les données de démo et dans `New-DemoData.ps1`, script de rafraîchissement des dates |
| 2 nov. | A-2026-01021 | Supprimer à la fin des tests de la phase 3, avant de refaire les captures (remplace « garder jusqu'à la phase 7 ») |
| 2 nov. | Calendrier avant le 15 déc. | Marge de sécurité : phase 3 le 1er déc., ménage le 3, captures refaites le 5, vidéo le 8, dernier export et vérification du redéploiement le 10 |
| 2 nov. | Fichiers hors Git | Copiés dans un dossier privé du OneDrive de Gween |
| 2 nov. | Routine de fin de phase | 8 points, appliquée à chaque phase ou étape terminée (voir plus haut) |
| 2 nov. | Mode démo (étape 3) | Accepté dans son principe, codé du 11 au 19 décembre avec l'ADR 0006, avancé si la phase 3 finit plus tôt. Hébergé sur Vercel, dans un projet séparé du portfolio |
| 2 nov. | Mise en ligne | Priorité changée : avant l'étape 4, fusionner dans `main` (étape A), publier une première version du portfolio (étape B, phase 8 avancée) et ajouter le projet au README du profil GitHub |
| 4 nov. | Portfolio | Retour à l'état initial : rien de fusionné dans `itsGween/portfolio`, branche et clone local supprimés, aperçus Vercel à supprimer par Gween, README du profil GitHub, `portfolio-pro` et `MyPortfolio` non touchés. La phase 8 et l'étape B sont retirées ; Gween déploiera elle-même plus tard (remplace la décision « Mise en ligne » du 2 nov. pour le portfolio) |
| 4 nov. | Vitrine du projet | Tout reste sur GitHub. Les captures et le GIF servent au README et à la documentation du dépôt. `docs/portfolio-etude-de-cas.md` devient une étude de cas complète FR et EN, avec les captures, sans renvoi vers le site |
| 4 nov. | Routine de fin de phase | Point 7 (portfolio) retiré ; 7 points, le reste inchangé |
| 4 nov. | Mode démo | Construit et documenté du 11 au 19 déc., mais pas déployé sur Vercel : Gween le déploiera elle-même (remplace « Hébergé sur Vercel » du 2 nov.) |
| 4 nov. | Étape C : cible du redéploiement | Environnement d'**essai** (standard), car c'est le scénario de réinstallation en entrevue après le 15 déc. Repli : 2e environnement Développeur avant le 15 nov., seulement si C1 montre un blocage |
| 4 nov. | Étape C : création et import | Environnement créé par l'assistant avec `pac admin create`, après avoir montré la commande ; connexions créées par Gween ; import de la solution **gérée** ; cible gardée jusqu'à son expiration ou jusqu'au 10 déc., puis décision de Gween |
| 4 nov. | Étude de cas complète du dépôt | Du 14 au 20 nov. |
| 8 nov. | Référence Mail à l'import | Importer avec la référence Mail vide : le flux 1 reste désactivé dans l'essai. Remplacer Mail par Office 365 Outlook dans le flux 1 en phase 4 ou 7, par le JSON puis par code, testé dans les deux environnements |
| 8 nov. | Test des flux de C4 | L'exécution planifiée du flux 2, lue dans `flowrun` le lendemain, remplace le test du flux 1 ; plan de C4 approuvé |
| 8 nov. | Document de reprise | `docs/reprise.md`, mis à jour à la fin de chaque étape (point 4 de la routine), avec un PDF daté dans `OneDrive\Sauvegardes\SuiviAIPRP` |
| 12 déc. | Plan de clôture | Dernier export, fusion, ménage, captures 01, 02, 03, 03b, 06, 14, vidéo sans son avec sous-titres FR et EN et `docs/video-script.md`, export final et documents avant le 14 déc. au soir ; mode démo après le 15 déc., sur un prompt séparé |
| 12 déc. | Phase 3 | Reportée dans un futur environnement ; captures 08 et 17 à 19 abandonnées pour l'instant ; séparation des tâches présentée comme conçue et testée par les flux, sans rôles |
| 12 déc. | Ménage | Option B : archiver puis supprimer A-2026-01021, A-2026-01022, leurs 11 activités et l'orpheline ACT-01037 ; cartons d'approbation en double reportés |
| 12 déc. | Essai et licence | Gween vérifie elle-même leur état dans les centres d'administration |
| 12 déc. | Vidéo | Image noire avec gdigrab : plan de repli (Gween enregistre avec Clipchamp), puis remplacé le soir même : l'assistant enregistre avec gfxcapture (fenêtre Chrome seulement) ; captures 14, 15 et 16 en images fixes (tests du 1er nov.) ; demande « Démo vidéo » archivée puis supprimée avec son accord |
| 12 déc. | Vidéo finale | Sans sous-titres et sans GitHub (2 min 45) ; le texte des sous-titres passe dans le script, révisé par Gween pour ses présentations ; conclusion orale à la place de GitHub ; anciennes versions gardées dans `video\anciennes-versions\` |
| 12 déc. | Étape 6 avancée | Export final, documents, PDF de reprise et fusion faits le soir du 12 déc. au lieu du 14 |

### Dates d'expiration et rappels (à vérifier au début de chaque séance)

| Élément | Début | Expiration | Rappel à faire à Gween |
|---|---|---|---|
| Licence « PowerApps Trial » de Gween | 6 nov. 2026 | **6 déc. 2026** | Accepter la prolongation proposée à l'expiration (+30 jours, jusqu'à 90 jours au total, soit au plus tard vers le 4 févr. 2027) |
| Environnement d'essai « Suivi AIPRP - essai » | 8 nov. 2026 | **vers le 7 déc. 2026** (29 jours restants le 8 nov. ; date exacte à lire dans les détails de l'environnement) | Prolonger dans les **7 derniers jours**, soit **entre le 1er et le 6 déc.** (une seule prolongation de 30 jours, jusque vers le 6 janv. 2027), dans le centre d'administration, « Prolonger l'essai » |
| Environnement Développeur actuel | — | suspendu le **15 déc. 2026**, supprimé le 15 janv. 2027 | Dernier export le 10 déc. |

Les deux minuteries de l'essai se terminent autour du 6 et du 7 déc. : rappel à partir du
29 nov., prolongation de l'environnement entre le 1er et le 6 déc., licence le 6 déc.

### Étape C : création de l'environnement d'essai (6 novembre)

Premier essai avec `pac admin create --name "Suivi AIPRP - essai" --type Trial --region canada
--currency CAD --language 1036 --domain suiviaiprp-essai` : échec immédiat, rien de créé
(vérifié avec `pac admin list` et `pac admin status`). Erreur `macroRegion 'canada' is not valid` :
bogue connu de PAC CLI (issue microsoft/powerplatform-vscode#1678), corrigé à partir de la
version 2.15. Version installée : 2.12.2 ; dernière version publiée le 6 nov. : 2.14.1.

Le 8 nov., Gween a créé l'essai dans le centre d'administration : type Essai (« Version
d'évaluation »), région Canada, Dataverse, français, CAD, URL `suiviaiprp-essai`, non géré, sans
applications Dynamics 365, sans exemples de données ni groupe de sécurité. Vérifié en lecture seule :
`pac admin list` le montre de type `Trial`, hébergé en `crm3` (Canada) ; `pac env list-settings`
donne `languagecode` 1036. `scripts/.env.essai` créé (ignoré par Git, copié dans OneDrive).
« Activer les code apps » n'est pas une colonne de la table `organization` : c'est le réglage
`powerApps_AllowCodeApps` de l'API Power Platform (paramètres de gestion de l'environnement).
Gween l'a activé dans le centre d'administration et a créé les connexions Microsoft Dataverse et
Approbations (vérifiées avec `pac connection list`, état « Connected »). Le connecteur Mail n'est
pas proposé dans l'essai : Microsoft le restreint pour les nouveaux locataires et les nouvelles
régions. `deploy/settings.essai.json` créé (ignoré par Git, copié dans OneDrive) : variables
renseignées (`gk_EnvoiCourrielActif` = `no`), références Dataverse et Approbations liées, Mail et
Office 365 vides. Constat et options documentés dans `docs/installation.md`.

**C4, 8 nov.** (plan approuvé par Gween) : export de la source identique au dépôt ; import de la
solution gérée réussi (1 min 42) ; flux 2 et 3 activés, flux 1 en brouillon (Mail) ; 15 demandes
et 39 activités importées ; aller-retour identique octet pour octet à `data/demo/` ; la code app
arrive avec la solution et s'ouvre (tableau de bord = 15, blanc à la première ouverture) ;
`app/power.config.json` inchangé (empreinte SHA-256 identique). Reste : lire l'exécution planifiée
du flux 2 du 9 nov. (8 h) dans `flowrun`. Détail dans `docs/installation.md`.

### Étape C1 : recherche (4 novembre, lecture seule, Microsoft Learn)

| Question | Constat |
|---|---|
| Fin des environnements Développeur non gérés | Confirmée : plus de création à partir du 15 nov. 2026, suspension à partir du 15 déc., suppression à partir du 15 janv. 2027. Les environnements d'essai ne sont pas touchés |
| Qui peut créer un essai (standard) | Il faut une licence qui y donne droit (essai ou plan Power Apps, Power Automate ou Dynamics 365). Le Developer Plan **ne suffit pas**, même pour un administrateur. Un seul essai par utilisateur |
| Paramètres du locataire | Création d'essai non restreinte (`disableTrialEnvironmentCreationByNonAdminUsers: false`) |
| Durée | Environnement d'essai : 30 jours, plus une prolongation de 30 jours dans les 7 derniers jours. Opérations possibles : création et suppression seulement (pas de sauvegarde ni de copie). Licence d'essai Power Apps : 30 jours, prolongeable jusqu'à 90 jours au total |
| Code apps | Réglage « Activer les code apps » à mettre dans l'environnement ; l'utilisateur qui lance l'application doit avoir Power Apps Premium (la licence d'essai donne le plan par utilisateur) |
| Flux et connecteurs premium | La licence d'essai couvre Dataverse, les connecteurs premium et Power Automate. Approbations et Mail sont standard |
| Cible à créer | Région Canada (comme la source, `crm3`), langue de base français (1036, celle de la solution), devise CAD |

### Pièges rencontrés en phase 1

| Piège | Solution |
|---|---|
| `new Date("AAAA-MM-JJ")` lit la date à minuit UTC, soit la veille à Ottawa | Calculer sur la partie `AAAA-MM-JJ`, sans conversion de fuseau |
| `toISOString()` donne la date de demain après 20 h à Ottawa | Construire la date du jour à partir de l'heure locale |
| Ajouter 30 jours en heure locale perd un jour au passage à l'heure avancée (30 mars au lieu du 31) | `ajouterJours` calcule en UTC sur des jours entiers |
| `getContext()` donne l'ID Entra, alors que le lookup attend un `systemuserid` | Appeler `WhoAmI` |
| `pa app add dataverse-api` ajoute aussi une source de données dans `power.config.json` | Normal ; fichier local, non versionné |
| `pac env fetch --xml` attend le XML en texte | Utiliser `--xmlFile`, avec un chemin Windows |
| `pac env fetch` refuse l'attribut `top` | Le retirer de la requête |
| `pa app push --non-interactive` exige l'environnement | Définir `PA_CLI_ENVIRONMENT_ID` à partir de `power.config.json`, sans l'afficher |
| Les activités du script de démo étaient écrites à minuit UTC | Les écrire à midi, heure locale |
| `.power/` est ignoré par Git, mais le code généré l'importe | À régler en phase 4, sinon le build échoue sur un clone neuf |
| Le préfixe `!` de Claude Code passe par Bash, qui retire les `\` d'une commande PowerShell | Lancer les scripts dans une fenêtre PowerShell séparée, surtout s'ils demandent une connexion par code |
| Une fonction PowerShell déroule un `byte[]` à sa sortie ; l'API répond « Stream was not readable » | Renvoyer le tableau avec `, [byte[]]...`. Une simulation ne révèle pas ce bug, car elle n'écrit rien |
| `Select-Object -First N` arrête le script en amont dès la N-ième ligne, même en pleine écriture | Rediriger la sortie vers un fichier. L'idempotence du script a permis de reprendre sans doublon |

### Prochaine étape

Phase 2 terminée. Prochaine étape : le plan de la phase 3 (sécurité), après l'accord de Gween.
Avant de la fusionner, tests verts : 27 tests unitaires, 12 tests Playwright, build. Détail de la
phase : application republiée et
vérifiée à l'écran (6 points), ADR 0003 mis à jour, `gk_dateecheance` confirmée modifiable,
`gk_daterappel` et `gk_ApprobateurProrogation` créées. Le flux 3 a été créé par code, désactivé, dans
la solution, à partir de `src/flows/approbation-prorogation.json`, puis relu dans le portail sans
rien enregistrer. Il est activé, et les tests de rejet et d'approbation sont réussis sur A-2026-01021,
qui est maintenant à « Prorogée » avec une échéance au 2026-12-06. `docs/flux.md` et l'ADR 0004 sont
à jour. Le 1er novembre, les flux 1 et 2 sont passés à la modification par code : le flux 1 écrit
« = no » (vérifié sur A-2026-01022, `ACT-01052`), le flux 2 utilise `gk_daterappel` et la variable
`gk_DestinataireRappels`. Le test du flux 2, lancé deux fois, a créé 12 cartons au premier passage et
aucun au second. Risque à contrôler avant la phase 4 : un enregistrement dans le portail pourrait
écrire une adresse dans un `defaultValue`.

Limite connue : la séparation des tâches n'est pas prouvée, car un seul compte réel demande et
approuve. Le blocage des statuts reste côté interface jusqu'aux rôles de la phase 3.

Décisions du 31 octobre sur le flux 3 : construction par code plutôt que dans le portail, retour à
la construction manuelle si la création échoue ou si le flux s'ouvre mal, activation seulement après
accord de Gween, vérification faite par l'assistant dans le navigateur plutôt que par Gween. Le flux 3
n'est jamais enregistré depuis le portail : toute modification passe par le JSON du dépôt, puis par
une mise à jour par code. En cas de rejet, le motif et l'échéance proposée sont inscrits au journal,
puis effacés de la demande ; en cas d'approbation, le motif reste dans la demande.

Pièges du flux 3 : la table `workflows` n'a pas de colonne `modeofexecution` ; le concepteur affiche
une ligne vide sous la condition `Decision` alors que le code ne contient qu'une comparaison ; la
table `flowrun` se remplit avec plusieurs minutes de retard ; une approbation répondue ne l'est
réellement que si `msdyn_flow_approval` est fermée (une première réponse n'a pas été enregistrée).

---

# Historique avant le programme de finalisation

## État par phase

- [x] **Phase 0** — Structure du dépôt, README FR/EN, architecture, `.gitignore`. Poussé sur GitHub.
- [x] **Phase 1** — Schéma Dataverse (`gk_demande`, `gk_activite`) créé par script, idempotent.
  15 demandes fictives + journal d'activité cohérent.
- [x] **Phase 2** — Pivot de canvas vers **code app React** (ADR 0002) en cours de route. 4 écrans
  fonctionnels (Tableau de bord, Liste, Détail, Nouvelle demande), bilinguisme FR/EN (contexte
  React, 68 clés), style GCDS, 12 tests Playwright + axe-core (zéro violation WCAG 2.1 AA). Vérifié
  manuellement dans le navigateur (`pa app run` + Local Play) avec un cycle complet de création.
- [~] **Phase 3** — Flux Power Automate, **en cours**. Voir détail ci-dessous.
- [ ] **Phase 4** — Sécurité et rôles (Agent AIPRP, Gestionnaire AIPRP) — pas commencée.
- [ ] **Phase 5** — ALM et GitHub Actions — pas commencée.
- [ ] **Phase 6** — Tests d'accessibilité manuels complémentaires (lecteur d'écran, contraste) — pas
  commencée (les tests automatisés de la Phase 2 couvrent déjà une bonne partie).
- [ ] **Phase 7** — Documentation finale, captures, étude de cas, `entrevue.md` — pas commencée.

## Détail Phase 3 — Flux Power Automate

| Flux | Statut |
|---|---|
| 1. Demande reçue (accusé de réception conditionnel) | ✅ Construit, activé, **les deux branches testées et confirmées** (voir résultats plus bas). |
| 2. Rappel quotidien des échéances | ✅ Construit, activé, **testé avec succès** (exécution manuelle, 3 cartes de rappel créées — voir `docs/flux.md`). |
| 3. Approbation de prorogation | Spécifié dans `docs/flux.md` (avec le statut *Prorogation demandée* ajouté), pas encore construit. |

Travail côté script/app déjà fait pour la Phase 3 :
- Statut `gk_statut = 100000015` (*Prorogation demandée*) ajouté à Dataverse — voir
  [ADR 0003](adr/0003-approbation-prorogation-par-flux.md).
- `app/src/pages/Detail.tsx` : le bouton « Approuver la prorogation » est retiré ; seul le flux 3
  peut approuver (séparation des tâches).
- Variable d'environnement `gk_EnvoiCourrielActif` (Booléen) créée pour activer/désactiver l'envoi
  de courriel sans modifier le flux 1.

### Résultats des tests — Flux 1, les deux branches

| Test | Variable | Demande de test | Résultat |
|---|---|---|---|
| Branche Si Non | `no` | « TEST FLUX 1 - Sans courriel 3 » | ✅ Activité `ACT-01038` créée en quelques secondes : « Envoi de courriel désactivé (variable d'environnement gk_EnvoiCourrielActif = false). » |
| Branche Si Oui | `yes` | « TEST FLUX 1 - Avec courriel » | ✅ Activité `ACT-01039` créée en quelques secondes : « Accusé de réception envoyé par courriel au demandeur (voir l'historique du flux pour le résultat). » |

✅ Les deux branches sont confirmées fonctionnelles. (Note : le texte du commentaire de la branche
Si Non dans le flux dit encore « = false » au lieu de « = no » — cosmétique seulement, aucun impact
fonctionnel.) Variable remise à `no` après le test (pas de boîte aux lettres réelle dans cet
environnement de développement) ; flux désactivé/réactivé pour appliquer le changement.

### Résultat du test — Flux 2, exécution manuelle

Exécuté manuellement sur les données de démo existantes (aucune donnée de test à créer, contrairement
au flux 1) : ✅ 3 demandes actives correspondaient au filtre (agent assigné + échéance ≤ 5 jours,
retard inclus) et 3 cartes « Rappel echeance - A-2026-... » sont apparues dans le centre
**Approbations**.

## Pièges rencontrés et solutions

| Piège | Contexte | Solution |
|---|---|---|
| **Séparateurs Power Fx en locale française** | Studio de Gween est en français : `,` devient `;` (arguments), `;` devient `;;` (instructions chaînées) — utilisé au départ pour l'itération canvas | Toutes les formules du dépôt (archivées dans `docs/archive/powerfx-canvas/`) écrites avec la syntaxe française dès le départ. Note dans `powerfx/README.md` (archivé). N'affecte plus le projet depuis le pivot vers la code app (Phase 2), qui n'utilise pas Power Fx. |
| **`parameters()` non déclaré** | En construisant le flux 1, la variable d'environnement n'apparaissait pas du premier coup dans le contenu dynamique ; une expression `parameters('Envoi de courriel actif (gk_EnvoiCourrielActif)')` tapée à la main a échoué à l'exécution (*"The workflow parameter ... is not found"*) car ce paramètre n'était déclaré nulle part dans la définition du flux | Ne jamais deviner une expression Power Automate à la main. Rouvrir l'étape/le flux et rechercher à nouveau dans le contenu dynamique (elle finit par apparaître), ou utiliser `environmentVariables('schemaname')` dans l'onglet Expression. Documenté dans `docs/flux.md` (« Pièges rencontrés en testant »). |
| **Variable Booléen : stockage `yes`/`no` vs comparaison `true`/`false`** | `scripts/New-EnvironmentVariable.ps1` créait la variable avec `defaultvalue = "false"` — accepté sans erreur par l'API, mais mal interprété par le portail (affichait « Non » indépendamment de la valeur écrite) | Deux couches distinctes : le **stockage** Dataverse d'une variable Booléen utilise le texte `yes`/`no` (script corrigé pour écrire `"no"`) ; la **comparaison** dans une condition de flux, une fois la variable lue comme booléen typé par Power Automate, utilise `true`/`false` (littéraux du langage d'expression). Les deux sont documentées séparément dans `docs/flux.md` pour ne pas les confondre. |
| **Office 365 Outlook indisponible → connecteur Mail** | Pas de licence Exchange/Outlook dans ce tenant de développement (limite connue depuis le début du projet) | Le connecteur **Mail** (`Send an email from your own email address`) envoie depuis une adresse générée par Microsoft, sans boîte aux lettres requise — utilisé à la place d'Office 365 Outlook dans le flux 1 pour un envoi réellement fonctionnel. Documenté dans `docs/flux.md`, à l'étape 5.1 du flux 1. |
| **Un flux activé ne relit pas une variable d'environnement modifiée** | En testant la branche Si Oui, un flux déjà activé peut continuer à utiliser l'ancienne valeur de la variable après qu'elle ait été changée dans le portail | Désactiver puis réactiver le flux après tout changement de valeur d'une variable d'environnement qu'il consulte. Documenté dans `docs/flux.md`, section « Variable d'environnement gk_EnvoiCourrielActif ». |
| Nom de code app en conflit avec l'app canvas existante | `pa app push` a échoué : `ApplicationDisplayNameIsInUse` — l'app canvas de l'itération abandonnée portait déjà le nom « Suivi AIPRP » | Renommage temporaire de la code app (`power.config.json` local, non commité) en « Suivi AIPRP (code app - dev) ». Renommage définitif prévu au ménage final (Phase 7), après suppression de l'app canvas. |
| Version périmée du CLI `pa` / Node.js trop ancien | `npm install -g @microsoft/power-apps-cli` installait la 0.6.7 (structure de commandes différente, pas `pa app init`) ; la version 1.0.2 exige Node ≥ 22, on avait Node 20 | Réinstallation explicite en version 1.0.2 + mise à jour de Node vers la 22 via `nvm`. |
| `GcdsButton` ne met pas à jour son `aria-label` après le rendu initial | Découvert par le premier échec d'un test Playwright (pas un bug de test) : après bascule de langue, le bouton gardait l'ancien `aria-label` — un vrai problème d'accessibilité | `key={langue}` sur le composant pour forcer React à le remonter à chaque changement de langue. Documenté dans `docs/accessibilite.md`. |
| GCDS charge des polices externes (Google Fonts, CDN GC) | La CSP par défaut des code apps (`font-src 'self'`, depuis le 30 janvier 2026) bloque ces origines | Accepté comme repli gracieux vers la police système ; documenté dans `docs/adr/0002-canvas-vs-code-app.md` et `app/src/index.css`. |
| Nom d'étape contenant `?` | En construisant le flux 2, nommer la condition « Agent assigné ? » a échoué à l'enregistrement (*InvalidWorkflowRunActionName*) | Les noms d'étapes Power Automate n'acceptent pas la ponctuation comme `?` — renommée « Agent assigné » (sans point d'interrogation). Documenté dans `docs/flux.md`. |
| Condition sur un lookup vide : `null` vs texte `"null"` | La condition « Agent assigné » du flux 2 comparait le champ de référence à la chaîne `"null"`, qui ne correspond jamais à une valeur vide | Utiliser le littéral d'expression `null` (sans guillemets) dans l'onglet Expression, pas le texte `"null"`. Documenté dans `docs/flux.md`. |
| `AssignedToMissing` sur une action Standard Approvals | L'ancien concepteur (design classique) du flux 2 n'enregistrait pas toujours les champs de l'action « Créer une approbation », causant *InvalidApprovalCreateRequestAssignedToMissing* à l'exécution malgré un champ « Attribuer à » visuellement rempli | Supprimer l'action et la recréer (plutôt que rouvrir/re-remplir), puis vérifier avec **Lire le code** (`</>`) que `assignedTo` apparaît dans le JSON avant d'enregistrer. Documenté dans `docs/flux.md`. |

## Nettoyage des données de test

✅ Les 4 demandes de test du flux 1 (`A-2026-01017` à `01020`) et leurs activités liées ont été
supprimées après la fin des tests (données fictives, aucune valeur pour la démo finale).
