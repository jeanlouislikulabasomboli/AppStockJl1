# 📦 StockLens — Gestion de stock photo-tracée

Application **une seule page** (`index.html`, HTML + CSS + JavaScript, aucune installation) pour gérer le stock
de plusieurs entités par un système de **prêts / restitutions** entre entités, avec **preuve photo** horodatée,
traçabilité complète et **cloud Telegram**.

> **Lancer** : ouvrez simplement `index.html` dans n'importe quel navigateur (téléphone, PC, tablette).
> Aucun serveur, aucune compilation. Pour l'utiliser hors ligne : enregistrez le fichier sur l'appareil,
> ou hébergez-le (GitHub Pages) et installez-le via *« Ajouter à l'écran d'accueil »*.

---

## ✨ Fonctionnalités

| Domaine | Détails |
|---|---|
| **Mouvements** | 2 opérations seulement : **Entrée** ⬇ et **Sortie** ⬆. Un mouvement concerne **plusieurs articles à la fois** (lignes multiples) avec zone, note et référence. Assistant pas-à-pas (5 étapes, une chose à la fois). |
| **Modèle économique** | Système de prêts entre entités : chaque mouvement a un **donneur** et un **receveur**. **Solde = Sorties − Entrées** : le rapport d'une entité montre **qui détient encore quoi**. |
| **Répertoire libre** | Entités, partenaires/contacts, groupes de diffusion, articles (code, unité, catégorie **de votre choix**), catégories, zones — tout est créé et nommé par l'utilisateur. |
| **Caméra** 📷 | Photo avec **date, heure, météo, zone GPS gravés** dans l'image ; mode **scan de documents** (N&B contrasté) ; **annotations** (flèches, zones de mesure, crayon, texte) ; **collage** multi-formes (2, 3 ou 4 photos en une). |
| **Météo** | Automatique et gratuite via [Open-Meteo](https://open-meteo.com) (sans clé) + géocodage inverse [BigDataCloud](https://www.bigdatacloud.com) ; animations soleil / lune (phases calculées) / pluie / nuages. Désactivable dans Réglages. |
| **Rapports** | 3 types : **Synthèse par article** (stock initial, sorties, entrées, soldes, stock final), **Chronologie** (par mouvement / jour / semaine / mois, stock avant/après), **Soldes par partenaire** (solde d'ouverture, sorties, entrées, solde). |
| **Filtres partout** | Période (aujourd'hui, jour, semaine, mois, année, personnalisé), entité, catégories, zones, recherche, **colonnes activables et réordonnables** — et vos choix sont **mémorisés**. |
| **Totaux** | Totaux par article, sous-totaux par partenaire/jour, totaux généraux — style tableau de bureau. |
| **Exports** | **PDF** pro (jsPDF + AutoTable, option photos en annexe), **CSV**, impression, **partage système** (Web Share API : envoie le PDF/photos directement vers WhatsApp, Telegram, e-mail…). |
| **Partage** | WhatsApp (`wa.me`), **Telegram en direct** (Bot API, sans quitter l'app), e-mail (`mailto:`), + sélection de **groupes de diffusion** avant validation d'un mouvement. |
| **Cloud Telegram** | Toutes les données (y compris photos) sont sauvegardées comme document JSON dans **votre canal Telegram** → retrouvées sur tout appareil/navigateur via **Restaurer**. |
| **Bilingue** | 🇫🇷 Français / 🇬🇧 English, un clic, mémorisé. |
| **Thèmes** | Sombre / clair, design épuré, bottom-nav mobile + rail desktop, PWA installable. |

---

## ☁️ Connecter le cloud Telegram (5 minutes, gratuit)

1. Dans Telegram, écrivez à **@BotFather** → `/newbot` → donnez un nom → **copiez le token** (ex. `123456:ABC-DEF…`).
2. Créez un **canal privé** (ex. « StockLens Cloud » — vous pouvez le renommer dans l'app).
3. Ajoutez votre bot comme **administrateur** du canal.
4. Récupérez l'**ID du canal** : ajoutez **@getidsbot** au canal (ou envoyez un message dans le canal puis
   interrogez @getidsbot) → ID négatif du type `-1001234567890`.
5. Dans **Réglages ☁️** : collez le token + l'ID → **Tester la connexion** → **Sauvegarder maintenant**.
6. Sur un autre appareil : mêmes token/ID → **Restaurer depuis le cloud**. Vos données et photos reviennent.

L'envoi au cloud après chaque mouvement est **automatique** (interrupteur à l'étape de validation).

## 📣 Notifier WhatsApp / Telegram / e-mail

- Dans le **Répertoire → Partenaires**, renseignez le **téléphone** (format international, ex. `+243…`) et/ou
  l'**e-mail** et/ou l'**ID Telegram** du contact.
- Créez des **groupes de diffusion** (ex. « Responsables ») pour prévenir plusieurs personnes d'un coup.
- À la validation d'un mouvement (ou depuis un rapport) : choisissez plateformes + destinataires → **Envoyer**.
- **Telegram en direct** : si le contact a un ID chat et que votre bot le connaît, le message part sans quitter l'app.
- **PDF & photos** : transmis via le **partage système** Android/Windows (cible WhatsApp/Telegram/Gmail) —
  c'est la voie fiable sans serveur ni API payante.

## 📷 Autorisations

- **Caméra** : autorisez l'accès lors de la première photo (HTTPS ou fichier local requis par le navigateur).
- **Position** : pour la météo et la zone automatiques — sinon saisissez la zone manuellement.

## 🖥️ Installation comme application (PWA)

- **Android/Chrome** : menu ⋮ → *Ajouter à l'écran d'accueil*.
- **iOS/Safari** : Partager → *Sur l'écran d'accueil*.
- **PC/Chrome-Edge** : icône ⊕ dans la barre d'adresse.

## 🧱 Notes techniques

- Un seul fichier, zéro dépendance à installer ; 2 bibliothèques CDN gratuites chargées à la demande :
  **jsPDF 2.5.1** + **jspdf-autotable 3.8.2** (si hors ligne, l'export PDF bascule sur l'impression navigateur).
- Données locales : `localStorage` (état + photos compressées). **Export/Import JSON manuel** disponible dans Réglages.
- Les périodes, colonnes, langue, thème… sont **mémorisés** entre les sessions.
