# Advanced Player Tracker

Mod Fabric **côté serveur** qui envoie les statistiques de tes joueurs (temps de jeu, kills, blocs, distance, sessions, succès…) vers **ta propre base Supabase**, pour alimenter un tableau de bord web : classements, profils, comparateur, statistiques du serveur, fil d'événements en direct.

- 🧩 **Serveur uniquement** : tes joueurs n'installent rien.
- 🔒 **Tes données restent chez toi** : base et site à toi, rien n'est partagé.
- ⚙️ **Sans code** : tout se règle dans un fichier de configuration.

> **Guide d'installation complet (base de données, site web, mod, dépannage) :**
> [Advanced-Player-Tracker-Web](https://github.com/TornadeTornade/Advanced-Player-Tracker-Web#installation)

## Prérequis

- Minecraft **1.21.11**, Fabric Loader **≥ 0.19.2**, **Java 21**
- [Fabric API](https://modrinth.com/mod/fabric-api)
- Un projet [Supabase](https://supabase.com) (le plan gratuit suffit pour un petit serveur) dans lequel tu as exécuté `sql/schema.sql` — voir le guide ci-dessus

## Installation rapide

1. Dépose le `.jar` dans `mods/` et **démarre le serveur une fois** : le fichier `config/advanced-player-tracker.json` est créé.
2. Arrête le serveur, ouvre ce fichier et remplis :
   ```json
   {
     "supabase_url": "https://xxxx.supabase.co",
     "supabase_secret_key": "ta clé SECRÈTE (service_role / secret)"
   }
   ```
3. Redémarre. La console doit afficher : `Connected to Supabase, the tracker is active.`

Au démarrage, le mod **teste la connexion** et te dit précisément quoi corriger si quelque chose ne va pas (clé refusée, clé publique collée par erreur, tables absentes, projet en pause…). Tant que la config est invalide, il reste désactivé sans rien casser.

> ⚠️ La clé **secrète** donne un accès total à ta base : ne la partage jamais et ne publie jamais le fichier de config. La clé **publique** va sur le site, jamais ici.

## Configuration

`config/advanced-player-tracker.json` :

| Champ | Défaut | Rôle |
|---|---|---|
| `supabase_url` | `""` | URL du projet Supabase |
| `supabase_secret_key` | `""` | clé secrète (`service_role` ou `sb_secret_…`) |
| `upload_interval_minutes` | `15` | fréquence d'envoi des stats (1 à 1440) |
| `track_sessions` | `true` | connexions/déconnexions, statut « en ligne », heures de pointe |
| `track_advancements` | `true` | succès débloqués (renvoyés seulement s'ils changent) |
| `disabled_stats` | `[]` | colonnes **jamais envoyées**, ex. `["jumps","items_dropped"]` |
| `chat_logging.log_chat` | `false` | enregistrer les messages du chat |
| `chat_logging.log_commands` | `false` | enregistrer les commandes |
| `chat_logging.extra_ignored_commands` | `[]` | commandes à ne jamais enregistrer (s'ajoutent à la liste de sécurité intégrée) |
| `chat_logging.max_message_length` | `500` | longueur maximale conservée par message |
| `debug` | `false` | logs détaillés |

Les variables d'environnement `TRACKER_SUPABASE_URL` et `TRACKER_SUPABASE_SECRET_KEY` remplacent les deux premiers champs (pratique pour les hébergeurs qui ne permettent pas d'éditer de fichier).

Colonnes utilisables dans `disabled_stats` : `playtime_seconds`, `deaths`, `player_kills`, `mob_kills`, `blocks_broken`, `blocks_placed`, `distance_meters`, `damage_dealt`, `damage_taken`, `jumps`, `items_enchanted`, `items_dropped`, `villager_trades`, `diamond_ores_mined`, `ancient_debris_mined`, `xp_level`, `advancements_completed`.

## Chat et commandes : désactivés par défaut

L'enregistrement du chat est **optionnel** et nécessite aussi le module `sql/modules/chat.sql`. Si tu l'actives :

- informe tes joueurs (ce sont des données personnelles) ;
- le mod n'enregistre **jamais** les commandes de connexion, de mot de passe ni de message privé courantes (`/login`, `/msg`, `/tell`, `/pm`…). Il ne peut pas connaître les commandes de tes autres mods : ajoute-les dans `extra_ignored_commands` ;
- selon ta configuration Supabase, ces messages peuvent être lisibles publiquement : voir la section *Sécurité et vie privée* du guide.

## Ce que fait le mod pour fiabiliser les données

- Ferme au démarrage les sessions restées ouvertes après un crash (les joueurs ne restent pas « en ligne » indéfiniment).
- Attend la fin des envois en cours à l'arrêt du serveur, pour ne pas perdre les dernières stats.
- Ne renvoie pas les succès qui n'ont pas changé, et limite le bruit dans les logs en cas d'erreur répétée.

## Compiler depuis les sources

```
./gradlew build
```

Le `.jar` est généré dans `build/libs/` (prends celui **sans** `-sources`).

## Licence

À définir par le mainteneur du dépôt.
