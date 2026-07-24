# Site BAOBAB studio

Ce dossier contient le site complet (plusieurs pages), prêt à être ouvert dans un navigateur ou déposé chez un hébergeur plus tard.

## Pages du site

- `index.html` → Accueil
- `studio.html` → Le Studio (à propos)
- `expertise.html` → Notre Expertise (approche + matériaux)
- `projets.html` → Nos Projets (portfolio complet)
- `engagement.html` → Engagement communautaire
- `contact.html` → Contact

Chaque page partage le même menu et le même style (dans `assets/css/style.css`), comme sur le site de référence. Pour ajouter une page, duplique un fichier existant et modifie son contenu.

## Structure

```
baobab-site/
├── index.html               → Accueil
├── studio.html               → Le Studio
├── expertise.html            → Expertise
├── projets.html               → Projets
├── engagement.html            → Engagement
├── contact.html                → Contact
├── assets/
│   ├── css/style.css       → tous les styles (couleurs, mise en page)
│   ├── js/main.js          → menu mobile + petites animations
│   └── img/
│       ├── logo.png                     → logo du studio
│       ├── hero.jpg                     → image d'accueil (grande bannière)
│       ├── texture-earth.jpg            → texture de terre (non utilisée par défaut, dispo si besoin)
│       ├── project-zaovic-full.jpg      → projet : Académie Zaovic (vue d'ensemble)
│       ├── project-zaovic-signage.jpg   → projet : Académie Zaovic (façade/enseigne)
│       ├── project-villa-night.jpg      → projet : villa de nuit
│       ├── project-tower-lattice.jpg    → projet : immeuble à claustra
│       ├── project-villa-colorful.jpg   → projet : villa colorée
│       ├── project-interior.jpg         → projet : intérieur / salon
│       ├── project-house-day.jpg        → projet : maison de jour
│       ├── project-villa-stone.jpg      → projet : villa en pierre
│       ├── project-shelter.jpg          → projet : abri humanitaire
│       └── project-construction.jpg     → chantier pisé (section "à propos")
```

## Comment remplacer une image ou le logo

1. Prépare ta nouvelle image (idéalement même format : JPG pour les photos, PNG pour le logo).
2. Donne-lui **exactement le même nom de fichier** que celle qu'elle remplace (ex. `hero.jpg`).
3. Dépose-la dans `assets/img/`, en écrasant l'ancienne.
4. Recharge la page dans le navigateur — c'est tout, aucune modification de code nécessaire.

Si tu veux ajouter une image avec un **nouveau nom**, il faudra aussi indiquer ce nom dans `index.html` (cherche la balise `<img src="assets/img/...">` correspondante).

## Modifier les textes

Tous les textes (titres, paragraphes, coordonnées) sont directement dans `index.html`, en clair — pas besoin d'outil spécial, un simple éditeur de texte suffit.

## Coordonnées actuellement affichées

- Téléphone : +226 51 47 66 68
- Email : Larbakere01@gmail.com
- Adresse : Ouagadougou, Burkina Faso

## Prochaine étape (hébergement)

Ce dossier n'est pas encore en ligne. Quand vous serez prêts, il pourra être déposé tel quel chez n'importe quel hébergeur web (Netlify, Vercel, OVH, o2switch, etc.) — aucune base de données n'est nécessaire, c'est un site 100% statique.
