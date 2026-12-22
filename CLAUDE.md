# Céline

Application web (PWA) en un seul fichier `index.html` pour Céline : ménage de la semaine, courses, repas, agenda.
Publiée par GitHub Pages depuis la branche `main` : https://nicolas06061997.github.io/Celine/
Projet indépendant de La Fine Crasse et de Krinkels Plan : ne rien mélanger.

L'utilisateur parle français et n'est pas développeur : réponses courtes, en français, étape par étape.

## À chaque modification de l'appli
1. Changer `APPV` en bas de `index.html` **et** `v` dans `version.json` (même valeur, format `AAAA-MM-JJ.n`, différente à chaque fois).
   Mettre dans `notes` de `version.json` une phrase courte : elle s'affiche dans « Nouvelle mise à jour disponible ».
   L'appli se recharge toute seule quand une nouvelle version est publiée (une fois par version, clé `celine-auto`), sinon bandeau.
   Le service worker est enregistré en `sw.js?v=APPV` : son cache (`celine-<version>`) change tout seul.
2. Commit + push sur `main` ; GitHub Pages publie en 2-3 minutes.

## Lancer
`python3 -m http.server 8000` puis `http://localhost:8000/`. Pas de build, aucune bibliothèque externe.

## Données
Objet `st` sauvegardé dans `localStorage` clé `celine1` : `tasks` (jour 0-6 = lundi-dimanche, 7 = n'importe quand ; `done` = lundi de la semaine où c'est fait), `shop` (`c` = index dans `CATS`, `q` = quantité), `hist`, `fav` (« Souvent acheté » : `{nom:{p épinglé,h retiré,u}}`), `meals`, `dishes` (nos plats `{id,t,ing,u}`), `events` (`cd` = compte à rebours sur l'accueil), `memo`, `bins`, `lists`, `infos`, `msgs`.
`tidy()` remet la semaine à zéro. Sauvegarde/restauration en JSON dans les réglages.

## Partage entre les téléphones de la famille
Firebase Realtime Database du compte Google de l'utilisateur (projet `celine-fcdb2`, Belgique).
`FB` = adresse de la base, `FAM` = code fixe : tout le monde qui ouvre l'appli partage `FB/familles/FAM.json`. Un seul lien à envoyer, rien à configurer.
Écoute en direct (EventSource) + relecture toutes les 30 s.
Chaque élément a `u` (date de modif.), les suppressions vont dans `gone` : `merge()` garde le plus récent, puis PUT du tout.
Toute modification doit mettre à jour `u` (ou `mu` pour les repas, `memoU` pour le pense-bête) puis appeler `save()`.
`name`, `mealsAuto`, `noBanner` restent propres à chaque téléphone.
Règles Firebase : `{"rules":{"familles":{"$code":{".read":"$code.length >= 20",".write":"$code.length >= 20"}}}}`
La session de développement ne peut pas joindre Firebase : tester avec un faux serveur (route Playwright).

## Ménage : « je m'en occupe »
Toucher le dessin d'une tâche (`claim()`) : `t.who`=profil, `t.whoW`=semaine (`weekKey()`), `t.wu`=heure ; `who:'-'` = personne cette semaine.
`t.own` = « Toujours fait par » (fenêtre de la tâche) : on ne peut choisir que soi ou personne, jamais quelqu'un d'autre (`ownChoices()`, demandé par l'utilisateur) ; `whoOf()` = pris cette semaine, sinon `own`. `t.by`/`t.byW` = qui l'a cochée (« ✓ Fait par… »).
Pas de classement « qui a fait le plus » (retiré à la demande de l'utilisateur, ne pas le remettre). `st.log` = ancien historique, plus rempli ni affiché, encore synchronisé et effacé après 400 jours (`logMin()`).
Pastille ronde à la couleur du profil (`profCol()`). Le lundi tout repart tout seul (rien à effacer). Notification aux autres : `claimReminders` (une par personne, 6 h max).

## Courses et repas
Quantité écrite avec l'article (`parseQ()` : « lait x2 », « 3x yaourts ») ; rajouter un article déjà dans la liste fait +1 (`shopAdd(nom,1)`).
« Souvent acheté » : `favList()`, `favSheet()` (📌 / ✕).
Chaque plat écrit à la main va dans `st.dishes` (`addDish()` sur `onchange`) ; le dé choisit dans toutes les idées ou « Nos plats » (`st.diceOwn`, local).
« Ingrédients → courses » (`mealsToShop()`/`addIng()`) préremplit les ingrédients connus et retient ceux qu'on écrit.

## Mes outils (carte en bas de l'accueil, `toolsCard()`)
Tout s'ouvre en fenêtre (`sheet`), rien n'alourdit les 5 onglets. Collections partagées comme le reste (`u` + `gone`).
- Poubelles `st.bins={id,e,n,date,w,rem,u}` : une date de collecte + toutes les `w` semaines (`binNext()`) ; carte verte la veille (`binCard()`) + notification la veille dès 19h.
- Listes à cocher `st.lists={id,e,t,items:[{id,t,ok,o}],u}` ; dans Firebase les lignes sont rangées par id (`pack()`/`unpack()`), pas en tableau.
- Infos utiles `st.infos={id,e,t,v,u}` ; numéros cliquables (`telify()`) ; 112, 1733, pharmacie.be.
- Messages `st.msgs={id,k,from,to,t,e,d,seen,u}` : petit mot (`mot-<de>-<pour>`, remplace la phrase du jour jusqu'à « Merci ») et coup de pouce (`pouce-<de>`, bandeau du jour chez les autres). Besoin de `st.me` (`needMe()`).
- Météo Open-Meteo (gratuit, sans clé) : `st.wxLoc` et cache `celine-wx`, propres au téléphone (`wxLoad()`, `wxLine()` dans le bandeau d'accueil).
- Confettis (`confetti()`) : tout le ménage du jour fait, ou anniversaire du jour (une fois par jour, clé `celine-cf`).
Anciennes versions : leur `merge()` oublie les nouvelles clés, mais un téléphone à jour les remet au prochain envoi (rien n'est perdu).

## Installation
Manifeste en plein écran (`display: fullscreen`, sans barres du téléphone sur Android ; `standalone()` le reconnaît).
Écran plein `#ins` (`showIns()`, `insHTML()`) au démarrage si l'appli n'est pas installée : adapte les explications
(WhatsApp/Messenger sur iPhone → bouton `x-safari-https://…` + étapes ; Android → `intent://` vers Chrome ; Safari → Partager ⬆️ → « Sur l'écran d'accueil »).
« Plus tard » le cache 24 h (clé `celine-ins`). Un iPhone ne permet pas d'installer automatiquement : seulement guider.

## Rappels (notifications)
Web Push : le premier téléphone qui active crée la paire de clés (`pushKey()`, WebCrypto) dans `FB/familles/FAM-pushkey` ; chacun s'abonne (`notifOn()`) et range l'abonnement dans `FB/familles/FAM-push/<id>.json`.
`.github/workflows/rappels.yml` lance `scripts/rappels.js` tous les quarts d'heure :
anniversaires la veille et le jour J (dès 7h) ; autres événements la veille dès 19h et dans les 95 min avant (si heure ; GitHub lance en pratique toutes les 30-45 min). `rem:false` sur un événement = pas de rappel.
Aussi : poubelles la veille dès 19h (`binReminders`), coups de pouce et petits mots dans les 6 h (`msgReminders`), envoyés seulement aux bons téléphones (abonnement avec `me`, sinon par prénom).
Chaque rappel n'est envoyé qu'une fois (clés notées 3 jours dans `FB/familles/FAM-sent`). Abonnements morts (404/410) supprimés.
Accueil : `alertCard()` met en haut les événements du jour (et ceux de demain) ; « À venir » commence à demain.
`sw.js` affiche la notification (`push`) et ouvre l'agenda au clic. Sur iPhone : seulement si l'appli est installée (iOS 16.4+).

## Horaire de travail (agenda)
`st.shifts` = types de journée (`{id,e,n,h,c,u}`, 6 par défaut `s1`…`s6`), `st.sched[date]={v:id,u}` (v vide = effacé), partagés comme le reste.
Heures d'un jour précis : `daySheet(k)` → `st.sched[k].h` (remplace les heures du type ; `shiftOn()` les fusionne).
« Ma semaine type » (`weekSheet()`/`applyPat()`, type + heures par jour, option 1 semaine sur 2) remplit une période ; « Recopier une semaine » (`repeatSheet()`) ; « Plusieurs jours » = mode pinceau (`paint`).
Les heures ne sont stockées dans `sched[k].h` que si elles diffèrent de celles du type (`schedVal()`) ; les fenêtres préremplissent les heures du type (`typeHM()`).
Jours de plus de 120 jours supprimés (`schedMin()`, aussi dans `merge()`). Horaire du jour et de demain sur l'accueil.

## Couleurs (propres à chaque téléphone)
`st.col` (couleur hex de `PALETTE`, couleur libre, ou `'rose'` = style d'origine) et `st.motif` (`fleurs`/`formes`/`uni`), jamais partagés.
`applyTheme()` calcule toutes les teintes depuis la couleur (`mix()`, assombrie si trop claire) et injecte `<style id="thm">` ; rose + fleurs = aucun style ajouté.
Choix par le bouton 🎨 en haut (`colorSheet()`) ou dans Réglages. Phrases neutres (`QUOTES2`) si le motif n'est pas « fleurs ».
Photo de fond : `localStorage` clé `celine-bg` (réduite à 1400 px, JPEG compressé, jamais partagée) ; `#bgph` fixe derrière tout, voile `st.bgVeil` (0.35 par défaut) + flou `st.bgBlur` (non par défaut) ; textes hors cadres sur une étiquette semi-opaque (`applyPhoto()`, `photoBlock()`).

## Profils (sauvegarde des réglages personnels)
`st.profiles` (partagé) = `{id,name,col,motif,veil,blur,ph,u}` ; `st.me` (local) = profil de ce téléphone. Photo du profil : `FB/familles/FAM-photo/<id>.json`.
Question « Qui utilise ce téléphone ? » (`whoSheet()`) après la première synchro si `st.me` est vide ; `applyMine()` (appelé dans `unpack()`) remet prénom, couleurs et photo du profil.
Tout réglage perso passe par `profSave()` / `photoUp()`. `navigator.storage.persist()` demandé au démarrage.

## Si la publication GitHub Pages reste bloquée
Erreur « in progress deployment » : relancer les jobs échoués du dernier « pages build and deployment » ; outil `.github/workflows/debloquer-pages.yml` (workflow_dispatch, entrée `sha`) pour clôturer un déploiement coincé ; sinon Settings → Pages : Branch None puis main.
