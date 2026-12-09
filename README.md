# Répertoire imagé & Kanban de prospection — Hôtels du Bénin

Tableau Kanban interactif et répertoire visuel regroupant **66 hôtels** répartis sur **7 villes du Bénin**, conçu pour le démarchage de [Welcome to Bénin](https://welcometobenin.com) (magazine-pays et annuaire touristique indépendant).

## Villes couvertes (66 établissements)
- **Cotonou** : 30 hôtels *(dont 2 déjà référencés)*
- **Porto-Novo** : 7 hôtels
- **Ouidah** : 6 hôtels
- **Abomey** : 6 hôtels
- **Natitingou** : 6 hôtels
- **Grand-Popo** : 6 hôtels *(dont 1 déjà référencé)*
- **Dassa-Zoumè** : 5 hôtels

## Utilisation
1. Ouvrir [`index.html`](./index.html) directement dans votre navigateur (`file://`) ou via GitHub Pages.
2. Filtrer par ville en un clic (*Toutes*, *Cotonou*, *Ouidah*, *Porto-Novo*, *Abomey*, *Dassa-Zoumè*, *Natitingou*, *Grand-Popo*), par segment, quartier ou texte libre.
3. Glisser-déposer les fiches entre **À contacter**, **Contacté** et **Référencé** (ou utiliser `←` / `→` et le sélecteur).
4. Contacter directement via **WhatsApp** (message pré-rempli adapté à la ville), **Tél**, **Site** ou **Maps**.
5. Cliquer sur *Éditer / Photo* pour ajouter des notes, mettre à jour les coordonnées ou remplacer une photo (stockage automatique dans `localStorage`), puis utiliser **Exporter JSON / CSV** pour sauvegarder.

## Fichiers
- `index.html` — Application Kanban & Grille photo autonome (HTML/CSS/JS pur, sans serveur requis).
- `hotels-benin.json` — Jeu de données structuré des 66 hôtels.
- `images/` — 66 images locales associées (`36` photos vérifiées + `30` visuels génériques provisoires marqués *« Photo à ajouter »*).
