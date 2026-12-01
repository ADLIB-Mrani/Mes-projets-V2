# Déploiement de la V2 sur Render

| Paramètre | Valeur |
| --- | --- |
| Dépôt cible | `https://github.com/ADLIB-Mrani/Mes-projets-V2` |
| Branche | `main` |
| Runtime | Node.js |
| Région | Frankfurt |
| Offre de calcul | Free |
| Build | `npm ci --include=dev && npm test && npm run build:render` |
| Démarrage | `npm run start:render` |

Site public : [https://portfolio-mohamed-mrani-v2.onrender.com/](https://portfolio-mohamed-mrani-v2.onrender.com/).

Déploiement `dep-dc7ae5nlot8c73925ta0` confirmé `live`, depuis le commit `7438a00dc857b84f97d1f53f1ad1a68de8cc8f39`. Service `srv-dc7ae57lot8c73925rvg`, dans l’espace Render `My Workspace` confirmé par l’utilisateur. Les pages, filtres, médias et API ont été vérifiés après publication.

## Configuration

Renseigner `SUPABASE_URL` et `SUPABASE_PUBLISHABLE_KEY` dans les variables du service. Utiliser une clé publiable active du projet `portfolio-but-sd`. Ajouter `NEXT_TELEMETRY_DISABLED=1`. Les valeurs réelles ne doivent pas apparaître dans les fichiers versionnés ou les journaux.

Le serveur écoute sur `0.0.0.0` et utilise `PORT`. La base est sur Supabase : aucune base Render supplémentaire n’est nécessaire.

## Vérifier la publication

1. Attendre la confirmation `live` de Render pour le commit déployé.
2. Vérifier `/api/health` : `status: ok`, `storage: supabase`, `version: 2`, `dataModel: atelier_sd`.
3. Vérifier les pages, les filtres, les médias et les styles.
4. Vérifier qu’un projet inconnu renvoie 404 et que la clé n’est pas présente dans les réponses.
5. Ajouter l’adresse obtenue au README.

L’offre gratuite peut se mettre en veille après une période d’inactivité et nécessiter un temps de redémarrage.
