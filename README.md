# Finora — prototype PWA

Finora est une application web progressive (PWA) de budget personnel, conçue pour être hébergée sur un site HTTPS puis ajoutée à l'écran d'accueil de l'iPhone depuis Safari.

## Contenu
- `index.html` : interface, logique et graphique circulaire SVG
- `manifest.json` : métadonnées d'installation PWA
- `sw.js` : cache de base pour disponibilité hors ligne

## Déploiement
1. Héberge les trois fichiers à la racine d'un site HTTPS (par exemple GitHub Pages, Netlify ou un hébergement personnel).
2. Ouvre l'adresse du site dans Safari sur iPhone.
3. Appuie sur Partager → Ajouter à l'écran d'accueil.
4. Pour la sauvegarde, utilise Réglages → Exporter une sauvegarde JSON régulièrement.

## Important
- Les données sont stockées dans le localStorage du navigateur sur cet appareil. Elles ne se synchronisent pas automatiquement entre appareils.
- Le stockage local peut être effacé si les données du navigateur sont supprimées. Exporte régulièrement le JSON.
- Ce prototype ne se connecte pas à la banque et ne récupère pas automatiquement les transactions.
- Les abonnements sont suivis dans une liste distincte; ils ne sont pas automatiquement ajoutés au camembert.
