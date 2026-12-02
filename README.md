# Matthéo Termine · Accessibilité web et pré-audit RGAA

Code source du [site professionnel de Matthéo Termine](https://mattheo-termine.fr/). Le pré-audit associe la vérification manuelle des critères RGAA applicables, des tests de parcours au clavier et au lecteur d’écran, et une analyse des difficultés d’interface et d’usage. Le site présente des exemples fictifs de tickets de correction et permet de demander un devis.

## Développement

Prérequis : Node.js 22.12 ou version ultérieure et npm.

```sh
npm ci
npm run dev
npm run build
npm run preview
```

Vite compile les sept pages et regroupe le CSS et le JavaScript dans `out/`. Les composants de navigation partagés se trouvent dans `src/header.html` et `src/footer.html`. Le script de l’accueil gère la comparaison des restitutions du lecteur d’écran, l’ouverture des tickets depuis un lien et la validation du formulaire de devis.

## Déploiement sur Cloudflare Pages

Utiliser la racine du dépôt comme répertoire de travail, `npm run build` comme commande de compilation et `out` comme répertoire de sortie. La configuration des redirections, des en-têtes HTTP et de l’indexation se trouve dans `public/`. Les routes publiques des pages HTML s’écrivent sans extension.

Le formulaire utilise Formspree. L’envoi natif reste disponible avec JavaScript désactivé. Les pages et feuilles de style sont servies par Cloudflare Pages. La [politique de confidentialité](https://mattheo-termine.fr/confidentialite) décrit la transmission des demandes et leur traitement.

## État de l’accessibilité

Le [rapport du 18 novembre 2026](AUDIT-RGAA.md) documente la version auditée à cette date. L’état de la version en ligne et le moyen de signaler une difficulté figurent sur la [page d’accessibilité du site](https://mattheo-termine.fr/accessibilite).
