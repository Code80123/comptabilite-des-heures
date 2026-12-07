# Pointage

Suivi du temps personnel, en français, pensé pour fonctionner seul : horloge de
pointage, pauses, calendrier, statistiques, congés et sauvegardes locales.

**Version : 1.1.0** — application web autonome (`pointage.html`) + application
Windows (`dist/Pointage.exe`).

## Fonctionnalités

- Pointage d'arrivée / départ, pauses et pause de midi automatique.
- Journée en cours, semaine type et départ estimé.
- Calendrier mensuel, édition d'un jour, types de journée (travail, congé,
  maladie, férié, télétravail…) et lieux personnalisés.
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

## Nouveautés 1.1.0

- Galerie de fonds enrichie : catégorie Noël, filtre par type et recherche par
  nom (insensible aux accents).
- Flocons animés avec densité réglable, sans effet sur les autres animations.
- Polices de Noël appliquées uniquement aux titres, chargées à la demande.
- Nouveau préréglage « Noël » : bokeh de lumières, neige, accent rouge et
  typographie Cinzel Decorative.
- Réglages réorganisés avec un sommaire collant et un repérage de la section
  active.

## Utilisation

### Dans un navigateur

Ouvrir `pointage.html` (ou `index.html`, qui redirige). Les données restent dans
le stockage local du navigateur, par origine. Pour changer de machine ou de
navigateur, utiliser **Réglages → Données → Exporter (JSON)** puis importer.

Une version en ligne peut être publiée avec GitHub Pages : le fichier
`index.html` redirige vers `pointage.html`.

### Application Windows

Lancer `dist/Pointage.exe`. Aucune installation n'est nécessaire.

- Les fichiers de l'application sont extraits dans
  `%LOCALAPPDATA%\Pointage` au premier lancement.
- Les données sont conservées dans le profil WebView2 de ce dossier.
- Microsoft Edge WebView2 est requis. Il est fourni avec Windows 11 et déjà
  présent sur la plupart des Windows 10 ; sinon l'application propose le
  téléchargement officiel au démarrage.
- L'application utilise l'origine stable `https://pointage.local`, ce qui garde
  les données d'une version à l'autre.
- Fermer la fenêtre suffit ; les données sont enregistrées au fil de l'eau.

## Développement

Le projet est volontairement sans dépendance de build pour le web :
`pointage.html` contient le HTML, le CSS et le JavaScript.

Pour reconstruire l'exécutable Windows :

```powershell
powershell -ExecutionPolicy Bypass -File .\build-exe.ps1
```

Le script télécharge le SDK `Microsoft.Web.WebView2` dans `.build/`, puis
compile `desktop/Pointage.cs` avec le compilateur .NET Framework intégré à
Windows. `dist/Pointage.exe` contient l'application web, les icônes et les DLL
WebView2 ; seul le moteur WebView2 doit être présent sur la machine.

Structure :

```
pointage.html          application complète
index.html             redirection vers pointage.html
manifest.webmanifest   métadonnées PWA
sw.js                  cache hors ligne minimal
icons/                 icônes PNG et SVG
assets/Pointage.ico    icône Windows
desktop/Pointage.cs    enveloppe WinForms + WebView2
desktop/app.manifest   DPI et compatibilité Windows
build-exe.ps1          construction de dist/Pointage.exe
dist/                  exécutable et empreinte SHA-256
```

Tests internes : dans l'application, `Ctrl+Shift+T` exécute les tests de base
(calculs de durées, chevauchements, import filtré, solde).

## Données et confidentialité

Aucun compte, aucun serveur applicatif, aucune télémétrie. Les données restent
sur l'appareil. Les seules requêtes externes sont les polices Google Fonts et
les vidéos Coverr lorsque le fond d'écran correspondant est choisi. Les exports
JSON/CSV sont générés localement.

## Crédits

- Vidéos : [Coverr](https://coverr.co), libres de droit.
- Polices : Google Fonts (Barlow, Inter, Manrope, DM Sans, etc.), dont les
  polices de Noël Cinzel Decorative, Mountains of Christmas, Great Vibes et
  Berkshire Swash, chargées uniquement lorsqu'elles sont choisies.
- Icônes et interface : projet Pointage.

## Licence

MIT — voir [LICENSE](LICENSE).
