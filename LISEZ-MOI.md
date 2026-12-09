# Ludo Arena : dossier prêt à mettre en ligne

Contenu du dossier :

- `index.html` : le jeu
- `manifest.webmanifest` : nom, couleurs et icônes de l'application
- `sw.js` : fait fonctionner le jeu sans connexion
- `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` : icônes

## 1. Mettre le jeu en ligne (gratuit)

Choisis une des trois options. Il faut un lien en `https://`.

**Netlify Drop (le plus simple)**
1. Va sur app.netlify.com/drop.
2. Glisse le dossier décompressé (pas le zip) dans la page.
3. Tu obtiens un lien. Tu peux le renommer dans les réglages du site.

**GitHub Pages**
1. Crée un dépôt public et envoie-y les fichiers.
2. Dans Settings, puis Pages, choisis la branche principale.

**Cloudflare Pages**
1. Crée un projet, choisis « Upload assets » et envoie le dossier.

## 2. Installer sur le téléphone

- **Android (Chrome) :** ouvre le lien, menu ⋮, puis « Installer l'application » ou « Ajouter à l'écran d'accueil ».
- **iPhone (Safari) :** ouvre le lien, bouton Partager, puis « Sur l'écran d'accueil ».

Ensuite le jeu s'ouvre en plein écran, comme une application, même sans connexion.

## 3. Faire une mise à jour

1. Remplace `index.html` (et les autres fichiers modifiés) par les nouveaux.
2. Dans `sw.js`, change `ludo-arena-v1` en `ludo-arena-v2`, puis `v3`, etc. Sans ça, les téléphones gardent l'ancienne version.
3. Remets le dossier en ligne.
4. Les joueurs reçoivent la nouvelle version à leur deuxième ouverture du jeu.

## 4. Étapes suivantes possibles

- Application Android (APK) ou Play Store : emballer ce dossier avec PWABuilder ou Capacitor.
- Mode en ligne : ajouter un serveur pour les salons et les parties en temps réel.
