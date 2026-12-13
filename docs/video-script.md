# Script de la vidéo de démonstration

Vidéo **muette et sans sous-titres** de **2 min 45** (1920x1080, 30 images/s), enregistrée le
**12 décembre 2026**. Le texte ci-dessous se dit à voix haute pendant la projection, en français ou
en anglais. Une version PDF du script, à garder sous les yeux pendant une présentation, se trouve à
côté de la vidéo.

Rangement, **jamais dans le dépôt** :

| Fichier | Emplacement |
|---|---|
| Vidéo finale `suivi-aiprp-demo.mp4` | `OneDrive\Sauvegardes\SuiviAIPRP\video\` |
| Script en PDF `suivi-aiprp-demo-script.pdf` | `OneDrive\Sauvegardes\SuiviAIPRP\video\` |
| Première version (3 min 30, avec GitHub et sous-titres FR) et ses fichiers `.srt` FR et EN | `OneDrive\Sauvegardes\SuiviAIPRP\video\anciennes-versions\` |

Ce script reste dans le dépôt.

## Ce que la vidéo montre, et ce qu'elle ne prétend pas

- Montré en direct : l'application publiée, la création d'une demande, le bilinguisme, le clavier,
  Dataverse (table et relation), l'exécution du flux 1 déclenchée par la création.
- Montré en images fixes : les captures 14, 15 et 16 des **tests du 1er novembre** (l'historique de
  Power Automate ne garde que 28 jours ; ces exécutions n'y sont plus).
- **Pas de rôles de sécurité** : la phase 3 est reportée. La séparation des tâches est présentée
  comme **conçue et testée par les flux** (l'agent demande, l'approbateur désigné décide), sans
  prétendre qu'elle est imposée par des rôles côté serveur.
- Les dates de démo datent de l'automne : 12 demandes apparaissent en retard, c'est normal.
- La demande « Démo vidéo » (A-2026-01023) créée pendant l'enregistrement a été archivée puis
  supprimée : l'environnement est revenu à 15 demandes et 39 activités.

## Script, partie par partie

Le minutage est celui de la vidéo finale, à la seconde. Le texte est prévu pour être dit à voix
posée dans la durée de chaque partie ; s'il déborde un peu, mettre la vidéo en pause.

### Partie 1 — Tableau de bord (0:00 – 0:18)

- **À l'écran** : l'application en français, page Tableau de bord : six tuiles de compteurs par
  statut et l'encadré rouge « En retard (12) ».
- **FR** : Voici Suivi AIPRP, une application Power Platform qui suit les demandes d'accès à
  l'information et de protection des renseignements personnels d'un bureau fédéral fictif. Le
  tableau de bord compte les demandes par statut, et l'encadré rouge signale celles dont l'échéance
  légale de 30 jours est dépassée.
- **EN** : This is ATIP Tracker, a Power Platform app that tracks access-to-information and privacy
  requests for a fictitious federal office. The dashboard counts requests by status, and the red
  box flags the ones past their 30-day legal deadline.

### Partie 2 — Une demande en retard et son journal (0:18 – 0:45)

- **À l'écran** : 0:20, ouverture de la fiche A-2026-01003 (Priya Chandra, données fictives) ;
  0:24, défilement jusqu'au Journal d'activité, visible de 0:25 à 0:45.
- **FR** : J'ouvre une demande en retard. Chaque demande a sa fiche : le type, la classification, la
  date de réception et l'échéance, calculée automatiquement. En bas, le journal d'activité garde la
  trace de chaque action, avec sa date et son heure ; il ne se modifie pas après coup. Les données
  de démonstration datent de l'automne, ce qui explique tous ces retards.
- **EN** : I open an overdue request. Each request has its own record: type, classification, date
  received and the deadline, computed automatically. At the bottom, the activity log keeps a
  timestamped trace of every action; it cannot be edited afterwards. The demo data dates from the
  fall, which explains all these overdue requests.

### Partie 3 — Création d'une demande (0:45 – 1:20)

- **À l'écran** : 0:45, formulaire « Nouvelle demande AIPRP » ; 0:51 à 0:56, saisie du nom
  « Démo vidéo », du courriel fictif `demo.video@example.com` et de l'objet ; 1:01, Soumettre ;
  1:02, message « Demande créée avec succès. » ; 1:03 à 1:20, fiche de la nouvelle demande
  A-2026-01023, avec son échéance et la première entrée du journal.
- **FR** : Je crée maintenant une demande. Le formulaire valide les champs obligatoires avant
  l'envoi. À la soumission, l'application attribue le numéro, ici A-2026-01023, calcule l'échéance
  légale à 30 jours, soit le 11 janvier, et inscrit la première entrée au journal : « Demande
  reçue ». Toutes ces données sont enregistrées dans Microsoft Dataverse.
- **EN** : Now I create a request. The form validates required fields before sending. On submit,
  the app assigns the number, here A-2026-01023, computes the 30-day legal deadline, January 11,
  and writes the first log entry: "Request received". All this data is stored in Microsoft
  Dataverse.

### Partie 4 — Bilinguisme et clavier (1:20 – 1:40)

- **À l'écran** : 1:22, bouton English : l'interface passe en anglais (« ATIP Tracker ») ; 1:26,
  retour en français ; 1:29, le focus clavier est visible sur le bouton ; 1:33 à 1:39, le lien
  « Aller au contenu principal » apparaît en haut à gauche.
- **FR** : L'interface est entièrement bilingue : un clic suffit pour passer de l'anglais au
  français, et aucun texte n'est codé en dur. Elle se parcourt aussi au clavier : le focus reste
  visible, et un lien d'évitement mène directement au contenu. L'application vise la norme WCAG 2.1
  AA ; les tests automatisés axe-core ne relèvent aucune violation.
- **EN** : The interface is fully bilingual: one click switches between English and French, and no
  text is hard-coded. It can also be used with the keyboard: focus stays visible, and a skip link
  goes straight to the content. The app targets WCAG 2.1 AA; automated axe-core tests report zero
  violations.

### Partie 5 — Dataverse : table et relation (1:40 – 2:02)

- **À l'écran** : Power Apps, table « Demande AIPRP » : 1:40, vue d'ensemble ; 1:46, colonnes
  personnalisées (préfixe `gk_`) ; 1:53, relations, puis 1:58, la relation un-à-plusieurs
  « Demande » vers « Activite » sélectionnée.
- **FR** : Passons dans les coulisses. Le modèle de données tient en deux tables Dataverse : la
  demande, avec ses colonnes personnalisées, et son journal d'activité. Les deux sont reliées par
  une relation un-à-plusieurs : une demande, plusieurs activités. Le tout fait partie d'une seule
  solution, Suivi AIPRP, exportée et versionnée.
- **EN** : Let's go behind the scenes. The data model is two Dataverse tables: the request, with
  its custom columns, and its activity log. They are linked by a one-to-many relationship: one
  request, many activities. Everything belongs to a single solution, Suivi AIPRP, exported and
  versioned.

### Partie 6 — Le flux 1 s'est déclenché (2:02 – 2:22)

- **À l'écran** : 2:02 à 2:11, page du flux « Demande reçue - accusé de réception », détails et
  historique des exécutions : une exécution réussie le 12 déc. à 19 h 17 ; 2:12 à 2:21, retour à
  la fiche A-2026-01023 : le journal porte une deuxième entrée, « Envoi de courriel désactivé
  (variable d'environnement gk_EnvoiCourrielActif = no). ».
- **FR** : La création de la demande a déclenché automatiquement le premier flux Power Automate,
  « Demande reçue », dont on voit ici l'exécution réussie. Une variable d'environnement décide si
  l'accusé de réception part par courriel. Dans cet environnement de développement, elle est
  désactivée : le flux l'inscrit donc au journal de la demande au lieu d'envoyer un courriel.
- **EN** : Creating the request automatically triggered the first Power Automate flow, "Request
  received"; here is its successful run. An environment variable decides whether the
  acknowledgement is emailed. In this development environment it is turned off, so the flow writes
  it to the request's activity log instead of sending an email.

### Partie 7 — Capture 14 : rappel quotidien sans doublon (2:22 – 2:30, image fixe)

- **À l'écran** : capture 14, historique des exécutions du flux 2, zoom lent.
- **FR** : Les trois images qui suivent sont des captures des tests du 1er novembre : l'historique
  de Power Automate ne garde que 28 jours. Le flux 2 envoie chaque matin un rappel des échéances.
  Lors du test du 1er novembre, il a envoyé douze rappels au premier passage et aucun au second,
  grâce à la date de rappel enregistrée sur chaque demande.
- **EN** : The next three images are screenshots from the November 1 tests: Power Automate only
  keeps 28 days of run history. Flow 2 sends a deadline reminder every morning. In the November 1
  test, it sent twelve reminders on the first run and none on the second, thanks to the reminder
  date stored on each request.

### Partie 8 — Capture 15 : flux 3 dans le concepteur (2:30 – 2:38, image fixe)

- **À l'écran** : capture 15, le flux 3 dans le concepteur (condition et deux branches), zoom lent.
- **FR** : Toujours tiré des tests du 1er novembre, voici le flux 3, qui gère les prorogations.
  L'agent demande une prorogation ; un approbateur, désigné par une variable d'environnement,
  l'approuve ou la rejette. C'est une séparation des tâches conçue et testée par les flux.
- **EN** : Still from the November 1 tests, this is flow 3, which handles extensions. The agent
  requests an extension; an approver, set by an environment variable, approves or rejects it. It is
  a separation of duties designed and tested through flows.

### Partie 9 — Capture 16 : exécution du flux 3 (2:38 – 2:45, image fixe, fondu final)

- **À l'écran** : capture 16, une exécution réussie du flux 3, zoom lent puis fondu au noir.
- **FR** : Et voici une exécution du test du 1er novembre : une demande rejetée, puis une demande
  approuvée. La demande approuvée passe au statut « Prorogée », avec sa nouvelle échéance et une
  entrée au journal.
- **EN** : And here is a run from the November 1 test: one request rejected, then one approved. The
  approved request moves to Extended, with its new deadline and a log entry.

### Conclusion orale (après la vidéo, environ 30 secondes)

- **À l'écran** : la dernière image (fondu au noir), ou la diapositive de fin de la présentation.
- **FR** : Pour résumer : une application bilingue et accessible, des données dans Dataverse et
  trois flux qui automatisent l'accusé de réception, les rappels et l'approbation des prorogations.
  Le code et la documentation sont publics sur GitHub, dans le dépôt itsGween/tracker-aiprp : on y
  trouve la solution dépaquetée, la définition des trois flux, les scripts PowerShell de
  déploiement, les décisions d'architecture et un guide d'utilisation avec captures. Le
  redéploiement a été testé le 8 novembre dans un environnement d'essai : solution importée,
  données identiques à l'octet près. Prochaines étapes : les rôles de sécurité Agent et
  Gestionnaire avec une validation côté serveur, le déploiement automatisé et un mode démo
  autonome. Merci de votre attention.
- **EN** : To sum up: a bilingual, accessible app, data in Dataverse, and three flows that automate
  the acknowledgement, the reminders and extension approvals. The code and documentation are public
  on GitHub, in the itsGween/tracker-aiprp repository: the unpacked solution, the three flow
  definitions, PowerShell deployment scripts, architecture decision records and a user guide with
  screenshots. Redeployment was tested on November 8 in a trial environment: solution imported,
  data identical down to the byte. Next steps: Agent and Manager security roles with server-side
  validation, automated deployment and a standalone demo mode. Thank you for your attention.

## Conseils pour la présentation

- Lancer la vidéo en plein écran, son coupé (elle est muette), et parler par-dessus.
- Repères utiles : 0:45 (création), 1:40 (coulisses), 2:22 (captures du 1er novembre).
- Si une partie demande plus de temps à l'oral, mettre en pause : les parties 2, 3 et 6 se
  terminent sur une image fixe qui supporte bien la pause.

## Comment la vidéo a été faite

- Enregistrée par l'assistant le 12 déc. 2026 avec ffmpeg, en capturant **uniquement la fenêtre
  Chrome** (source `gfxcapture`, Windows.Graphics.Capture, curseur système masqué), accélération
  matérielle de Chrome désactivée le temps de l'enregistrement. L'essai précédent avec `gdigrab`
  donnait une image noire. Jamais tout l'écran.
- Quatre prises, montées en 13 segments recadrés à l'intérieur de la page : ni onglets, ni barre
  d'adresse, ni bandeau de l'extension, ni panneau « Références de connexion ». Captures 14, 15 et
  16 insérées avec un zoom lent.
- Vérifiée image par image (une image par seconde) : aucune adresse courriel réelle (seulement les
  adresses fictives `demo.video@example.com` et `@exemple-fictif.ca` des données de démo), aucun
  identifiant, aucune notification. Le nom de la propriétaire du flux 1 apparaît sur la page du
  flux (partie 6).
- Limites assumées : le pointeur de l'extension et, sur quelques secondes, une petite étiquette
  orange d'action de l'extension sont visibles.
