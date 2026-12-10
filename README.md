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

## V0.2 — Learning Architecture (26/11/2026)
- Migration du stockage V0.1 vers schéma 2, même clé localStorage. Export JSON recommandé avant mise à jour.
- Parcours Create / Import / Adapt : choix du mode, saisie manuelle et association de liens ; pas d'extraction automatique.
- Séances : original, prévu, réalisé, débrief, adapté ; historique par capture manuelle, consultation JSON, pas de restauration automatique.
- ICF : six séances, bilan EXP-001 ajouté sans écraser les notes existantes. Les exemples agrégés sont publics dans le code.
- Tests : migration sur fixture et idempotence réussies ; interactions navigateur, stockage réel et publication Pages non vérifiés.
- Limites : stockage par navigateur, pas de serveur ni IA, pas de transfert de fichiers, pas de synchronisation.


## V0.3.2 — Single Source of Truth (10/12/2026)
- Calendrier : création unique des séances, durée brute dérivée des horaires ou saisie manuelle sans horaires, durée nette après pause.
- Module Builder : durée en lecture seule, activités hors pause, avertissement si blocs Pause différents du calendrier.
- Cadrage : valeurs calculées à partir des séances, anciennes valeurs conservées dans le JSON.
- Export individuel compatible avec l’import de sauvegarde ; attention, l’import remplace tous les projets après confirmation. Ancien format individuel accepté.
- Schéma 3 et clé de stockage inchangés. Export complet recommandé avant essai.
- Validation : syntaxe JavaScript et huit assertions de logique réussies (durées, pauses, horaires invalides/incomplets, durée manuelle, import ancien format, bloc négatif). Tests navigateur, migration réelle, persistance, mobile et déploiement Pages non vérifiés.
