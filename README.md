# Design Studio V0.1 — Project Setup

Application statique HTML/CSS/JavaScript, sans dépendance ni serveur applicatif.

## Utilisation
Ouvrir index.html dans un navigateur de bureau, ou servir le dossier avec `python -m http.server 8000` puis ouvrir http://localhost:8000. Le stockage local dépend de l'origine ; privilégier une URL stable. Exporter régulièrement une sauvegarde JSON. L'import remplace les projets après confirmation.

## GitHub Pages
Créer un dépôt, déposer index.html, README.md et .nojekyll à la racine de main. Settings > Pages > Deploy from a branch > main > / (root) > Save. Attendre l'adresse publiée. Aucun build nécessaire. Ne pas publier de données privées : le cas ICF contient seulement un résumé agrégé, sans liens de collecte ni réponses individuelles. Pour une publication publique, retirer aussi le cas réel si nécessaire. Les liens privés peuvent être ajoutés dans l'interface locale.

## Limites
Pas de compte, synchronisation, chiffrement applicatif, IA, import de documents ni collecte Tally intégrée. Ressources par URL seulement. Le stockage peut être effacé par le navigateur ; plusieurs onglets peuvent écraser leurs modifications. Les statuts sont manuels ; une valeur vide marquée connue reste à compléter. Les objectifs ICF sont une synthèse, l'évaluation et le calendrier sont à confirmer. Le journal EXP-001 ne prétend pas mesurer l'impact.

## Tests
Syntaxe JavaScript vérifiée avec node --check. Tests navigateur tentés via Chromium/Playwright, bloqués par la politique de navigation de l'environnement (ERR_BLOCKED_BY_ADMINISTRATOR). Validation fonctionnelle à effectuer : créer un projet, modifier nom/statut, vérifier checklist et mail, recharger, basculer entre projets, ajouter un lien et une expérimentation, exporter/importer JSON, vérifier sur mobile. Aucun déploiement effectué.