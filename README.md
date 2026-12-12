# Pointage

Suivi du temps personnel, en français, pensé pour fonctionner seul : horloge de
pointage, pauses, calendrier, statistiques, congés et sauvegardes locales.

**Version 1.3.1 — application web autonome, 100 % HTML/CSS/JavaScript. Aucun
exécutable, aucune installation.**

- **Ouvrir l'application :** <https://code80123.github.io/comptabilite-des-heures/>
- **Télécharger :** <https://code80123.github.io/comptabilite-des-heures/telecharger.html>
- **Code source :** <https://github.com/Code80123/comptabilite-des-heures>

## Pourquoi il n'y a plus d'exécutable Windows

L'ancienne version proposait `Pointage.exe`, un exécutable .NET non signé qui
embarquait le moteur WebView2. Windows Defender le signalait à tort comme un
virus (faux positif classique sur ce type d'exécutable). Plutôt que de courir
après les signatures, le projet est désormais **uniquement web** :

- aucun fichier `.exe`, `.msi` ou installateur n'est distribué ;
- le téléchargement ne contient que du HTML, du CSS, du JavaScript, du JSON et
  des images ;
- l'application peut être installée comme une application de bureau (PWA)
  depuis Edge ou Chrome, sans passer par un exécutable.

## Fonctionnalités

- Pointage d'arrivée / départ, pauses et pause de midi automatique.
- Journée en cours, semaine type et départ estimé.
- Calendrier mensuel, édition d’un jour, sélection multiple, sélection de périodes
  (Maj + clic), sélection complète du mois et application groupée des types de journée.
- Import des vacances scolaires et jours fériés en Suisse (par canton) et en France
  métropolitaine (zones A, B et C), avec conservation locale pour le mode hors ligne.
- Distinction entre vacances scolaires, jours fériés et congés personnels : les
  vacances scolaires importées ne consomment pas le solde de congés personnels.
- Statistiques : heures travaillées, prévues, solde, séries, répartition,
  activités des 26 dernières semaines, top 5 des journées.
- Vue globale : mois, année, congés posés et solde cumulé.
- Impression du bilan mensuel (rapport propre, sans l'interface).
- Export CSV (compatible tableur) et JSON, import avec contrôle des données.
- Thèmes, polices, couleurs, effets, mini-fenêtre et fonds d'écran.
- Galerie de 16 vidéos en boucle libres de droit (Coverr), avec vignettes,
  recherche, filtres par catégorie et repli animé hors ligne.
- Ambiance de Noël : six vidéos hivernales, sapin, flocons de neige réglables,
  police de titres festive optionnelle et raccourci « Fond de Noël aléatoire ».
- Sommaire collant dans les réglages et navigation rapide entre les sections.
- Fonctionne hors ligne (hors vidéos et polices web) ; données stockées
  localement dans le navigateur.

## Nouveautés 1.3.1

- **Calendrier** : sélection multiple refaite (plus de clignotement), glisser pour
  sélectionner, Ctrl+A (mois), Ctrl+Maj+A (année), Tout le mois / année / Lun→Ven /
  Week-ends / Inverser, clic sur un nom de jour, barre d'actions flottante, bouton
  Annuler, raccourcis S, PgUp/PgDn, T, Échap.
- **Noël, tout en CSS** : guirlande de LED, boules suspendues, sapin lumineux, neige qui
  se pose sur les cartes et au sol (balayable à la souris), barre en sucre d'orge,
  compte à rebours. Réglages → Noël (automatique du 25 nov. au 6 janv.).
- **Nouveau chargement** compact et animé, indicateur discret pour les fonds.
- Plus d'animations (secondes, bouton Arriver, anneau d'objectif, cases du calendrier).
- Corrections : double rendu à chaque changement de page, curseurs de réglages plus
  fluides, fenêtre Nouveautés qui s'ouvre en haut, message « fond hors ligne » unique.

## Nouveautés 1.3.0

- Calendrier : sélection de plusieurs dates, sélection d'une période avec Maj + clic,
  sélection par dates de début/fin ou mois entier, puis application groupée d'un type.
- Import des vacances scolaires et jours fériés de Suisse par canton via
  [OpenHolidays API](https://www.openholidaysapi.org/en/).
- Import des vacances scolaires de France métropolitaine (zones A, B, C), à partir
  du calendrier du ministère de l'Éducation nationale ; jours fériés à partir des
  données Etalab / calendrier.api.gouv.fr, relayées par
  [Le Jour Off](https://lejouroff.fr/api/).
- Les événements importés restent disponibles hors ligne après importation.
  Une connexion internet est nécessaire pour le premier import et les actualisations.
- Les vacances scolaires et les jours fériés sont distincts des congés personnels.
  Ils ne diminuent pas le solde des congés personnels.
- Fenêtre « Nouveautés » à l'ouverture de la version 1.3.0, avec un bouton pour
  la rouvrir depuis les réglages.
- Conservation du style original, des thèmes, des fonds animés, des statistiques,
  des exports et du fonctionnement hors ligne.

**Sources et couverture :** OpenHolidays publie des données suisses par subdivision,
mais la couverture des dates scolaires dépend des données disponibles pour chaque
canton. Pour la France, les données importées concernent la France métropolitaine et
les zones A, B et C. Vérifie toujours les périodes affichées avec l'autorité scolaire
locale avant de t'y fier comme calendrier officiel personnalisé.

## Utilisation

### En ligne (recommandé)

Ouvrir <https://code80123.github.io/comptabilite-des-heures/>. Rien à installer.
L'application fonctionne dans Edge, Chrome, Firefox et Safari. Après la première
visite, elle reste disponible hors ligne grâce au service worker.

### Télécharger

Trois possibilités, toutes sans exécutable :

1. **Fichier HTML unique** —
   <https://code80123.github.io/comptabilite-des-heures/pointage.html> :
   clic droit → « Enregistrer sous… », ou bouton de téléchargement sur la page
   <https://code80123.github.io/comptabilite-des-heures/telecharger.html>.
   Le fichier s'ouvre par double-clic. Les icônes et le mode hors ligne sont
   optionnels.
2. **Pack web complet (ZIP)** —
   <https://github.com/Code80123/comptabilite-des-heures/releases/latest/download/Pointage-web.zip> :
   HTML, icônes, manifeste et service worker, pour héberger le site soi-même.
3. **Code source (ZIP)** — bouton vert **Code → Download ZIP** sur GitHub. Le
   dépôt ne contient que des fichiers web.

### Installer comme application (PWA)

Aucun `.exe` n'est téléchargé : le navigateur crée un raccourci et une fenêtre
dédiée.

- **Microsoft Edge :** ouvrir l'application, menu `…` → **Applications** →
  **Installer ce site en tant qu'application**.
- **Google Chrome :** ouvrir l'application, cliquer sur l'icône d'installation
  dans la barre d'adresse (ou menu `⋮` → **Installer Pointage**).
- **Firefox :** pas d'installation PWA sur ordinateur ; ajouter la page aux
  favoris.

L'application installée utilise le même stockage que la version ouverte dans le
navigateur : les données restent disponibles.

### Ancienne version Windows

L'ancien `Pointage.exe` n'est plus distribué et a été retiré du dépôt. Si vous
l'avez encore installé et que vous voulez récupérer vos données :

1. ouvrir l'ancienne application si Windows le permet encore ;
2. aller dans **Réglages → Données → Exporter (JSON)** ;
3. installer ou ouvrir la version web, puis **Réglages → Données → Importer un
   JSON**.

Les données de l'ancienne application étaient stockées dans
`%LOCALAPPDATA%\Pointage` (origine `https://pointage.local`). La version web
utilise l'origine du site ; un export/import est donc nécessaire pour transférer
les données. Vous pouvez ensuite désinstaller l'ancienne application et son
dossier.

## Données et confidentialité

Aucun compte, aucun serveur applicatif, aucune télémétrie. Les données restent
sur l'appareil, dans le stockage local du navigateur (par origine). Les seules
requêtes externes sont les polices Google Fonts et les vidéos Coverr lorsque le
fond d'écran correspondant est choisi. Les exports JSON/CSV sont générés
localement.

Pour changer de machine ou de navigateur, utiliser **Réglages → Données →
Exporter (JSON)** puis importer le fichier.

## Développement

Le projet est volontairement sans dépendance de build : `pointage.html` contient
le HTML, le CSS et le JavaScript. Il suffit d'éditer ce fichier.

Structure :

```
pointage.html          application complète
index.html             redirection vers pointage.html
telecharger.html       page de téléchargement
manifest.webmanifest   métadonnées PWA
sw.js                  cache hors ligne minimal
icons/                 icônes PNG et SVG
.github/workflows/     publication automatique sur GitHub Pages
```

Tests internes : dans l'application, `Ctrl+Shift+T` exécute les tests de base
(calculs de durées, chevauchements, import filtré, solde).

La publication est automatique : chaque push sur `main` déclenche le workflow
GitHub Actions qui déploie les fichiers web sur GitHub Pages. Aucun binaire
n'est produit.

## Crédits

- Vidéos : [Coverr](https://coverr.co), libres de droit.
- Polices : Google Fonts (Barlow, Inter, Manrope, DM Sans, etc.), dont les
  polices de Noël Cinzel Decorative, Mountains of Christmas, Great Vibes et
  Berkshire Swash, chargées uniquement lorsqu'elles sont choisies.
- Icônes et interface : projet Pointage.

## Licence

MIT — voir [LICENSE](LICENSE).
