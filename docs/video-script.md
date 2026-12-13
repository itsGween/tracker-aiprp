# Script de la vidéo de démonstration

Vidéo de 3 min 30 environ, enregistrée par Gween le **13 décembre 2026** dans Chrome, avec
Clipchamp, **sans son**. La voix (français) est enregistrée ensuite dans Clipchamp, par-dessus la
vidéo. Les sous-titres français sont incrustés dans le MP4 final ; les fichiers `.srt` français et
anglais sont livrés à part.

Rangement : la vidéo, ses sous-titres et l'original Clipchamp vont dans
`OneDrive\Sauvegardes\SuiviAIPRP\video\`, **jamais dans le dépôt**. Ce script reste dans le dépôt.

Pourquoi Gween enregistre elle-même : l'essai d'enregistrement automatique de la fenêtre Chrome
(ffmpeg, gdigrab) du 12 déc. a donné une image noire (Chrome affiché par la carte graphique), et
filmer tout l'écran est exclu.

## Ce que la vidéo montre, et ce qu'elle ne prétend pas

- Montré en direct : l'application publiée, la création d'une demande, le bilinguisme, le clavier,
  Dataverse, l'exécution du flux 1 déclenchée par la création, le dépôt GitHub.
- Montré en images fixes : les captures 14, 15 et 16 des **tests du 1er novembre** (l'historique de
  Power Automate ne garde que 28 jours ; ces exécutions n'y sont plus).
- **Pas de rôles de sécurité** : la phase 3 est reportée. La séparation des tâches est présentée
  comme **conçue et testée par les flux** (l'agent demande, l'approbateur désigné décide), sans
  prétendre qu'elle est imposée par des rôles côté serveur.
- Les dates de démo datent de l'automne : 12 demandes apparaissent en retard, c'est normal.

## Avant d'enregistrer (liste de vérification)

- [ ] « Ne pas déranger » activé ; Teams, Outlook et toute fenêtre de clavardage fermés.
- [ ] Chrome : barre de favoris masquée (Ctrl + Maj + B), zoom de l'onglet à **80 %** (Ctrl + -
      deux fois), un seul onglet utile.
- [ ] Ouvrir une fois `make.powerautomate.com` et choisir le compte dans le sélecteur, **avant**
      l'enregistrement : le sélecteur affiche des adresses courriel et ne doit pas apparaître dans
      la vidéo.
- [ ] Application publiée ouverte depuis Power Apps > Applications > « Suivi AIPRP (code app -
      dev) », langue en **français**, bandeau gris « This app is in a Developer environment » fermé
      (croix à droite).
- [ ] Données : 15 demandes (somme des tuiles = 15). Ne rien modifier d'autre que la création de
      la demande « Démo vidéo ».
- [ ] Les captures `docs/images/14-flux2-historique.png`, `15-flux3-concepteur.png` et
      `16-flux3-execution.png` sont à portée de main pour Clipchamp.
- [ ] Faire une répétition complète sans enregistrer, avec la page « Répétition » ci-dessous.

**Jamais à l'écran** : barre d'adresse, adresses courriel (sauf `demo.video@example.com`, fictive),
panneau **« Références de connexion »** des pages de flux, valeurs des variables d'environnement,
sélecteur de compte. **Ne jamais cliquer** sur Enregistrer dans un flux, ni sur Activer, Désactiver,
Supprimer ou Exécuter.

## Réglages de Clipchamp : enregistrer seulement l'onglet Chrome

Les libellés peuvent varier légèrement selon la version de Clipchamp.

**Méthode recommandée : Clipchamp dans Chrome, partage d'un onglet.** Seul le contenu de la page est
filmé : ni barre d'adresse, ni onglets, ni notifications.

1. Dans Chrome, ouvrir Clipchamp dans un **nouvel onglet** (`app.clipchamp.com`, compte Microsoft
   personnel ou professionnel), puis **Créer une vidéo**.
2. Panneau de gauche : **Enregistrer et créer** > **Écran** (pas « Écran et caméra »).
3. Micro : **aucun micro** (ou micro coupé) — la voix sera ajoutée plus tard.
4. Cliquer sur le bouton d'enregistrement. Dans la fenêtre de partage de Chrome, choisir l'onglet
   **« Onglet Chrome »**, sélectionner l'onglet de l'application Suivi AIPRP, **décocher**
   « Partager aussi le son de l'onglet », puis **Partager**.
5. Tout le parcours se fait **dans ce même onglet** : on y navigue de l'application vers Power Apps,
   puis vers GitHub, en tapant les adresses dans la barre d'adresse (elle n'est pas filmée). Ne pas
   ouvrir de nouvel onglet : il ne serait pas filmé. Si un lien ouvre un nouvel onglet, revenir à
   l'onglet partagé, ou utiliser le bouton « Partager cet onglet à la place » de Chrome.
6. À la fin : **Arrêter le partage** (bandeau de Chrome), puis **Enregistrer et modifier** dans
   Clipchamp. Limite : 30 minutes par enregistrement.

**Repli : application Clipchamp de Windows.** Elle ne propose que « Fenêtre » ou « Écran entier »,
pas l'onglet. Choisir **Fenêtre** > Google Chrome (jamais « Écran entier »), puis, au montage,
**Rogner** le haut de l'image pour retirer les onglets et la barre d'adresse, et vérifier chaque
seconde.

## Montage dans Clipchamp

1. **Couper les temps morts** : placer la tête de lecture, **Scinder** (S), sélectionner le morceau
   inutile, **Supprimer**. À couper en priorité : attentes de chargement, attente de l'exécution du
   flux 1, toute image où apparaît le panneau « Références de connexion » ou une adresse courriel.
2. **Insérer les captures 14, 15 et 16** (après la partie 6, voir le tableau) :
   - **Importer un média** > choisir les trois PNG dans `docs\images\`.
   - Placer la tête de lecture à la fin de la partie 6, **Scinder** si besoin, puis glisser
     `14-flux2-historique.png` sur la piste vidéo à cet endroit, suivie de
     `15-flux3-concepteur.png` puis `16-flux3-execution.png`.
   - Durée de chaque image : **14 = 8 s, 15 = 8 s, 16 = 7 s** (sélectionner l'image, puis tirer son
     bord droit sur la piste, ou saisir la durée dans le panneau de propriétés).
   - Remplissage : **Ajuster** (l'image entière reste visible, bandes autour). Optionnel : un effet
     de zoom lent, s'il est proposé dans l'onglet Effets ; sinon, aucun effet.
3. **Voix** : **Enregistrer et créer** > **Audio**, lire les pitchs ci-dessous en suivant la vidéo
   (ou enregistrer partie par partie et caler chaque morceau).
4. **Exporter** en **1080p**, nommer le fichier `suivi-aiprp-demo-2026-12-13.mp4`, le copier dans
   `OneDrive\Sauvegardes\SuiviAIPRP\video\`, puis donner son chemin à l'assistant.
5. **Après l'export, l'assistant** : recale les sous-titres sur la durée réelle de chaque partie
   (ffprobe), produit le MP4 avec les sous-titres français incrustés (ffmpeg, à partir du fichier,
   sans capture d'écran), et range les `.srt` FR et EN dans le même dossier OneDrive. Il archive
   puis supprime la demande « Démo vidéo » avec l'accord de Gween (connexion Dataverse à relancer
   dans une fenêtre PowerShell séparée).

## Script détaillé, partie par partie

Minutage cible du montage final. Les pitchs sont faits pour être lus à voix posée dans la durée.

### Partie 1 — Tableau de bord (0:00 – 0:18)

- **À l'écran** : application, Tableau de bord, en français. Laisser les tuiles et l'encadré « En
  retard » visibles 3 secondes, sans bouger.
- **Pitch FR** : Suivi AIPRP est une application Power Platform qui suit les demandes d'accès à
  l'information d'un bureau fédéral fictif. Le tableau de bord compte les demandes par statut et
  signale celles dont l'échéance légale de 30 jours est dépassée.
- **Pitch EN** : ATIP Tracker is a Power Platform app that tracks access-to-information requests for
  a fictitious federal office. The dashboard counts requests by status and flags those past their
  30-day legal deadline.

### Partie 2 — Une demande en retard et son journal (0:18 – 0:45)

- **À l'écran** : cliquer sur « A-2026-01003 — Priya Chandra » dans l'encadré « En retard ». La
  fiche s'ouvre ; descendre lentement jusqu'au **Journal d'activité**. Ne rien enregistrer.
  Attention : la fiche affiche le courriel fictif de la demandeuse (`exemple-fictif.ca`) ; passer
  vite dessus, ou couper au montage.
- **Pitch FR** : Chaque demande a sa fiche : type, classification, réception et échéance calculée.
  Le journal d'activité garde la trace de chaque action, avec sa date et son heure, et ne se modifie
  pas. Les dates de démo datent de l'automne, d'où ces retards.
- **Pitch EN** : Each request has its own record: type, classification, date received and computed
  deadline. The activity log keeps a timestamped trace of every action and cannot be edited. The
  demo dates are from the fall, hence the overdue requests.

### Partie 3 — Création d'une demande (0:45 – 1:20)

- **À l'écran** : **Nouvelle demande**. Remplir :
  Type « Accès à l'information » ; Nom « Démo vidéo » ; Courriel `demo.video@example.com` ;
  Objet « Démonstration du parcours de création » ; Date de réception : laisser la date du jour ;
  Classification « Non classifié ». **Soumettre**, puis ouvrir la fiche de la nouvelle demande
  (Liste des demandes > recherche « Démo ») et montrer l'échéance et la première entrée du journal.
- **Pitch FR** : Je crée une demande. L'application valide les champs obligatoires, attribue le
  numéro, calcule l'échéance légale à 30 jours et inscrit la première entrée au journal. Toutes les
  données sont enregistrées dans Microsoft Dataverse.
- **Pitch EN** : I create a request. The app validates required fields, assigns the number,
  computes the 30-day legal deadline and writes the first log entry. All data is stored in
  Microsoft Dataverse.

### Partie 4 — Bilinguisme et clavier (1:20 – 1:40)

- **À l'écran** : **Tableau de bord**, bouton **English** (titre « ATIP Tracker »), puis
  **Français**. Cliquer dans une zone vide de la page, puis appuyer sur **Tab** : le lien « Aller
  au contenu principal » apparaît. Appuyer encore sur Tab deux ou trois fois pour montrer le focus.
- **Pitch FR** : L'interface est entièrement bilingue, sans texte codé en dur. Elle se parcourt au
  clavier, avec un lien d'évitement, et vise WCAG 2.1 AA : les tests automatisés axe-core ne
  relèvent aucune violation.
- **Pitch EN** : The interface is fully bilingual, with no hard-coded text. It is keyboard
  accessible, with a skip link, and targets WCAG 2.1 AA: automated axe-core tests report zero
  violations.

### Partie 5 — Dataverse : table et relation (1:40 – 2:02)

- **À l'écran** : dans le même onglet, aller sur `make.powerapps.com` (environnement « Environnement
  de Gween Kangah »), **Tables** > « Demande AIPRP » > **Colonnes** (colonnes `gk_`), puis
  **Relations** : relation un-à-plusieurs vers « Activite ».
- **Pitch FR** : Le modèle de données tient en deux tables Dataverse : la demande et son journal
  d'activité, reliés par une relation un-à-plusieurs. Le tout fait partie d'une solution, Suivi
  AIPRP, versionnée dans le dépôt.
- **Pitch EN** : The data model is two Dataverse tables: the request and its activity log, linked by
  a one-to-many relationship. Everything belongs to one solution, Suivi AIPRP, versioned in the
  repository.

### Partie 6 — Le flux 1 s'est déclenché (2:02 – 2:22)

- **À l'écran** : **Flux** > « Demande reçue - accusé de réception ». La page de détails affiche à
  droite le panneau « Références de connexion », qui contient une adresse courriel : **descendre
  tout de suite** jusqu'à « Historique des exécutions » (et couper au montage la seconde où le
  panneau est visible). Ouvrir l'exécution qui vient d'avoir lieu (elle peut mettre une minute à
  apparaître : attendre, puis couper l'attente). Montrer la condition et la branche suivie. Quitter
  par **Précédent**, sans rien enregistrer.
- **Pitch FR** : La création a déclenché le flux Demande reçue. Une variable d'environnement décide
  de l'envoi de l'accusé de réception : désactivé dans cet environnement de développement, le flux
  l'inscrit au journal au lieu d'envoyer un courriel.
- **Pitch EN** : The new request triggered the Request received flow. An environment variable
  controls the acknowledgement email: it is turned off in this development environment, so the flow
  logs it in the activity log instead of sending an email.

### Partie 7 — Capture 14 : rappel quotidien sans doublon (2:22 – 2:30, image fixe, 8 s)

- **À l'écran** : `14-flux2-historique.png`.
- **Pitch FR** : Le flux 2 envoie chaque matin un rappel des échéances. Test du 1er novembre : douze
  rappels au premier passage, aucun au second, grâce à une date de rappel enregistrée.
- **Pitch EN** : Flow 2 sends a deadline reminder every morning. November 1 test: twelve reminders
  on the first run, none on the second, thanks to a stored reminder date.

### Partie 8 — Capture 15 : flux 3 dans le concepteur (2:30 – 2:38, image fixe, 8 s)

- **À l'écran** : `15-flux3-concepteur.png`.
- **Pitch FR** : Le flux 3 gère les prorogations : l'agent demande, et un approbateur désigné par
  variable d'environnement approuve ou rejette. Un circuit de séparation des tâches, conçu par flux.
- **Pitch EN** : Flow 3 handles extensions: the agent requests one, and an approver set by an
  environment variable approves or rejects it. A separation-of-duties process, built with flows.

### Partie 9 — Capture 16 : exécution du flux 3 (2:38 – 2:45, image fixe, 7 s)

- **À l'écran** : `16-flux3-execution.png`.
- **Pitch FR** : Test du 1er novembre : rejet, puis approbation. La demande passe à « Prorogée », avec
  la nouvelle échéance et une entrée au journal.
- **Pitch EN** : November 1 test: a rejection, then an approval. The request moves to Extended, with
  the new deadline and a log entry.

### Partie 10 — Le dépôt GitHub (2:45 – 3:15)

- **À l'écran** : dans le même onglet, `github.com/itsGween/tracker-aiprp`. Montrer le README
  (aperçu, diagramme d'architecture), puis les dossiers `src/solution` (solution dépaquetée),
  `src/flows` (définitions des flux), `scripts` et `docs/adr`.
- **Pitch FR** : Tout est dans le dépôt : la solution dépaquetée, la définition des trois flux, des
  scripts PowerShell de déploiement et les décisions d'architecture. Le redéploiement a été testé le
  8 novembre dans un environnement d'essai : solution importée, données identiques à l'octet près.
- **Pitch EN** : Everything is in the repository: the unpacked solution, the three flow
  definitions, PowerShell deployment scripts and architecture decision records. Redeployment was
  tested on November 8 in a trial environment: solution imported, data identical down to the byte.

### Partie 11 — Conclusion (3:15 – 3:30)

- **À l'écran** : README, section « Feuille de route ».
- **Pitch FR** : Prochaines étapes : les rôles de sécurité Agent et Gestionnaire, avec une
  validation côté serveur, le déploiement automatisé et un mode démo autonome. Merci de votre
  attention.
- **Pitch EN** : Next steps: Agent and Manager security roles with server-side validation,
  automated deployment and a standalone demo mode. Thank you for watching.

## Répétition : les gestes dans l'ordre (une page)

À garder ouvert à côté pendant l'enregistrement. Entre deux gestes, compter deux secondes.

| # | Geste | Vérifier |
|---|---|---|
| 0 | Clipchamp : Enregistrer et créer > Écran, sans micro > Onglet Chrome = l'app, son décoché > Partager | Seul l'onglet est partagé |
| 1 | Tableau de bord, ne pas bouger 3 s | Somme des tuiles = 15 |
| 2 | Clic « A-2026-01003 — Priya Chandra » | Passer vite sur le courriel |
| 3 | Descendre jusqu'au Journal d'activité, 3 s | Rien d'enregistré |
| 4 | Nouvelle demande | |
| 5 | Type Accès à l'information · Nom « Démo vidéo » · Courriel `demo.video@example.com` · Objet « Démonstration du parcours de création » · Classification Non classifié | Date du jour préremplie |
| 6 | Soumettre | « Demande créée avec succès. » |
| 7 | Liste des demandes > recherche « Démo » > ouvrir la fiche > journal | Échéance = réception + 30 j |
| 8 | Tableau de bord > English > Français | Titre « ATIP Tracker » |
| 9 | Clic dans une zone vide > Tab | « Aller au contenu principal » |
| 10 | Barre d'adresse : `make.powerapps.com` > Tables > Demande AIPRP > Colonnes | Bon environnement |
| 11 | Relations | Un-à-plusieurs vers Activite |
| 12 | Flux > Demande reçue - accusé de réception > **descendre aussitôt** | Panneau « Références de connexion » hors de l'image |
| 13 | Ouvrir la dernière exécution (attendre si besoin) > montrer la condition > Précédent | Jamais Enregistrer |
| 14 | Barre d'adresse : `github.com/itsGween/tracker-aiprp` > README | |
| 15 | `src/solution` > retour > `src/flows` > retour > `scripts` > retour > `docs/adr` | |
| 16 | README > Feuille de route, 3 s | |
| 17 | Arrêter le partage > Enregistrer et modifier | |
| 18 | Montage : couper les attentes, insérer 14 (8 s), 15 (8 s), 16 (7 s) après le geste 13 | Aucune adresse courriel réelle |
| 19 | Voix, export 1080p, copie dans `OneDrive\Sauvegardes\SuiviAIPRP\video\` | Chemin donné à l'assistant |

## Sous-titres

Les fichiers `suivi-aiprp-demo.fr.srt` et `suivi-aiprp-demo.en.srt` reprennent les pitchs ci-dessus,
sur le minutage cible. Ils sont préparés le 12 déc. dans `OneDrive\Sauvegardes\SuiviAIPRP\video\`
et recalés sur la vidéo réelle après le montage.
