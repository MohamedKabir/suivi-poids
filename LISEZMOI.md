# Suivi poids — installation

Application web installable (PWA), 100 % hors ligne. Les données restent sur le téléphone (localStorage).

## Déployer (5 minutes, gratuit)

**Option A : Netlify Drop (le plus simple)**
1. Sur un ordinateur, ouvre https://app.netlify.com/drop
2. Glisse-dépose le dossier `suivi-poids` décompressé.
3. Tu obtiens une adresse https://xxxx.netlify.app

**Option B : GitHub Pages**
1. Crée un dépôt, pousse les fichiers à la racine.
2. Settings → Pages → Branch `main` / root.
3. Adresse : https://<utilisateur>.github.io/<depot>/

**Option C : ton serveur Nginx**
Copie le dossier dans un vhost servi en HTTPS (obligatoire pour l'installation).

## Installer sur le téléphone
- **Android (Chrome)** : ouvre l'adresse → menu ⋮ → « Installer l'application » / « Ajouter à l'écran d'accueil ».
- **iPhone (Safari)** : bouton Partager → « Sur l'écran d'accueil ».

## Sauvegarde
Onglet **Profil** → Exporter (JSON) une fois par semaine. Import possible sur un autre téléphone.
Ne vide pas les données du navigateur sans export préalable.
