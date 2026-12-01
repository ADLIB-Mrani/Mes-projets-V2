# Vérification de la V2 — 1er décembre 2026

- Application construite avec Next.js en mode production ; contrôle TypeScript réussi.
- Quatre tests de filtres, confidentialité, données inconnues et liens externes réussis.
- Vingt contrats SQL du carnet et six contrats de raccordement de l’application réussis sur Supabase, sous le rôle visiteur pour les contrôles de lecture. Les fixtures ont été annulées.
- Contrôle de sécurité Supabase sans anomalie signalée.
- Douze routes vérifiées sur le serveur Node.js local de production : pages, API, médias et projet inconnu en 404. La feuille de style est accessible.
- L’API de santé confirme `storage: supabase`, `version: 2`, `dataModel: atelier_sd` et un projet publié.
- Le projet renvoyé par l’API pointe vers le dépôt cible de la V2 ; les données personnelles non renseignées restent inconnues.
- Le fichier CSS est identique à celui de la V1 : SHA-256 `b4231d3a768d46afb31772c97c97fbf86f592d2810300adda9bb0bb2cc9ad986`.

Publication confirmée sur [https://portfolio-mohamed-mrani-v2.onrender.com/](https://portfolio-mohamed-mrani-v2.onrender.com/), déploiement `dep-dc7ae5nlot8c73925ta0` à l’état `live`. Les contrôles HTTP des pages, des API, des médias, du CSS et du JavaScript ont réussi. L’API de santé confirme explicitement la version 2 et le modèle `atelier_sd`.

Vérification dans le navigateur : accueil, navigation vers les projets, filtre C2 donnant zéro résultat, réinitialisation revenant à un projet, détail et liens vers le nouveau dépôt. La vérification ne couvre pas toutes les tailles d’écran.

Les workflows du nouveau dépôt ont réussi pour `7438a00dc857b84f97d1f53f1ad1a68de8cc8f39` : [application](https://github.com/ADLIB-Mrani/Mes-projets-V2/actions/runs/46630930438) et [PostgreSQL](https://github.com/ADLIB-Mrani/Mes-projets-V2/actions/runs/46630930429).

La récupération des journaux Render était temporairement indisponible (erreur 503 du service de consultation des journaux). Le statut natif de déploiement et les contrôles HTTP publics ont été obtenus indépendamment.

Les deux workflows de la branche de préparation ont également réussi : [application](https://github.com/ADLIB-Mrani/Test-Portfolio24-11/actions/runs/46628263169) et [PostgreSQL vierge](https://github.com/ADLIB-Mrani/Test-Portfolio24-11/actions/runs/46628262976), pour la source `c1fbf789eb2754fc4116c6671286f923f61b9ad7`.
