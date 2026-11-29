# Taddia

*Un jour après l'autre.*

Taddia est un carnet d'auto-observation pour noter, en un geste, ses consommations de substances (classification DSM-5) et de jeux d'argent. Les données restent **uniquement sur l'appareil** de l'utilisateur.

> **Ce n'est pas une application médicale.** Taddia est un outil d'auto-observation, sans valeur diagnostique ni thérapeutique. Elle ne promet aucun effet, ne remplace pas un avis médical et n'est pas un dispositif médical.

## Contenu du dépôt

| Dossier | Rôle |
|---|---|
| `docs/` | L'application (PWA : HTML, CSS et JS sans dépendance, polices et icônes incluses). C'est ce dossier qui est mis en ligne. |
| `design/` | Maquettes, galerie des écrans, widgets, écran d'ouverture (page et vidéo), source de l'icône. |

## Fonctions

- Choix des suivis, saisie en un tap avec l'heure, journal du jour et des jours passés, modification et suppression d'une prise.
- Partage d'un résumé (texte ou CSV) vers un destinataire (« Mes partages »), export et effacement des données (« Mes données »).
- Écran d'ouverture court (la graine qui devient une pousse) à la 1re ouverture, puis une ouverture sur dix.
- Avertissement obligatoire au premier lancement : Taddia est une application de suivi personnel, non médicale (bouton centré, apparaît 2 s après la fin de l'animation).
- Fonctionne hors ligne une fois installée. Politique de confidentialité incluse (`docs/confidentialite.html`).

## Mettre en ligne (GitHub Pages)

1. Dépôt → **Settings → Pages**.
2. *Source* : **Deploy from a branch**, branche `main`, dossier **/docs**.
3. L'adresse est de la forme `https://<utilisateur>.github.io/Taddia/`. Ouvrez-la dans Safari sur l'iPhone, puis **Partager → Sur l'écran d'accueil**.

Les widgets d'écran d'accueil et d'écran verrouillé ne sont que des maquettes (`design/Widgets.html`) : une PWA ne peut pas en créer, il faudrait une app iOS native.

## Notes techniques

- Les clés de stockage local gardent le préfixe `consonote-` (ancien nom du projet) pour ne pas perdre les données existantes.
- Pour revoir l'écran d'ouverture à la demande, ajouter `#splash` à l'adresse de l'application.
- Polices : Instrument Sans, Instrument Serif, IBM Plex Mono (licences OFL dans `docs/fonts/`).

## Versions

- **1.09** : nettoyage du projet (propositions et fichiers devenus inutiles supprimés).
- 1.08 : pause de 2 s avant le bouton de l'avertissement.
- 1.07 : avertissement obligatoire « application non médicale » au premier lancement ; écran d'ouverture avec graine, terre relevée.
- 1.06 : écran d'ouverture Ascension intégré.
- 1.05 : accroche « Un jour après l'autre ».
- 1.04 : icône pousse sur ciel bleu.
- 1.0x : renommage en Taddia, widgets avec « − » et « + », Mes partages, entrées modifiables.
