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


## V0.3.3 — Guided Design Workflow (27/12/2026)

- Brief & calendrier : suppression des sélecteurs de statut ; la checklist est déduite des champs renseignés. Les anciennes valeurs restent dans le JSON, visibles en lecture seule. La durée habituelle (utile sans horaires), la pause, la salle et le matériel sont communs au module ; chaque séance peut déroger à ces valeurs. Une exception vide hérite, 0 minute est une pause explicite. Les horaires complets priment sur la durée habituelle. Les horaires incomplets ou invalides bloquent la génération. Le volume et les durées nettes sont calculés.
- Créer les créneaux par lot, puis passer à Concevoir. Les sources par URL, le référentiel d'origine et le scénario initial restent disponibles. Historique & suivi conserve les débriefings, versions et expérimentations séparément.
- ChatGPT : préparer/copier ou télécharger le prompt, le soumettre manuellement à ChatGPT, puis coller ou charger sa réponse JSON. Relire le prompt avant partage (notamment les liens et contenus confidentiels). Le schéma strict contrôle le projet, les IDs, les types, les dimensions, le budget net et les pauses ; aucun HTML n'est interprété. Prévisualisation sans écriture ; confirmation explicite ; changement du projet ou du JSON après prévisualisation invalide la confirmation. Les blocs, titres et objectifs remplacés sont archivés dans l'historique de chaque séance. Les sources, le calendrier, les observations et les autres projets restent inchangés. Le contenu pédagogique et les références doivent toujours être validés par le formateur.
- Activités : déplacements haut/bas ou vers une autre séance avec le même ID ; créneaux recalculés, solde de temps et pauses visibles. Les supports sont signalés à vérifier ; le bouton « Supports vérifiés » ne modifie pas les documents.
- Migration additive, schéma 3 et clé `design-studio-v01` inchangés. Les durées et pauses héritées différentes du paramètre commun restent des exceptions. Copie brute avant migration conservée sous `design-studio-v01-pre-v033` si le quota le permet et exportable via l'interface. Les anciennes valeurs restent conservées pour traçabilité, mais ne sont plus les valeurs actives. Une sauvegarde JSON exportée avant changement reste fortement recommandée, surtout avant un retour à une version ancienne.
- Limites : stockage local par navigateur, pas de synchronisation ni protection contre les écritures concurrentes, pas d'API IA, pas d'import PDF/PPTX ou de création automatique de supports, pas de vérification des sources par l'application. Les versions archivées sont consultables/exportables ; pas de restauration automatique d'une séance. Pas d'horaires transminuit. Les créneaux d'activité incluent uniquement les blocs explicitement positionnés (insérer les blocs Pause pour refléter les pauses). Les calculs ne mesurent pas la qualité pédagogique.
- Tests reproductibles : `node tests/guided.test.cjs` (19 groupes, DOM et stockage simulés : migration, compatibilité, navigation, calculs, import rejeté, prévisualisation, validation, conservation, réorganisation, persistance simulée, sauvegarde corrompue). Syntaxe JavaScript vérifiée avec Node. Le navigateur Chromium local ne pouvait pas démarrer (exécutable manquant) ; la recette mobile et la persistance réelle dans le navigateur de Vincent restent à valider.


- Recette complémentaire sur la version GitHub Pages V0.3.3 publiée (27/12/2026) : en-tête, migration du projet ICF depuis la V0.3.2, présence d'EXP-001 et de la sauvegarde pré-migration ; création temporaire de deux séances 210 min/20 min → 380 min nettes ; génération du prompt, prévisualisation et import d'un JSON de test, réorganisation et persistance après actualisation vérifiés dans Chrome. Projet temporaire nettoyé, ICF toujours présent. La recette mobile et celle sur les données personnelles de Vincent restent à réaliser.
