# Ce qu'on trouve dans Grafana, dépôt par dépôt

Le but : savoir ce qui se passe sur la radio sans se connecter au serveur.
Tout arrive dans la stack Grafana Cloud `fluffradioofficiel` : métriques dans
`grafanacloud-prom`, logs dans `grafanacloud-logs`. Sur le serveur, c'est Alloy
(`alloy/config.alloy`) qui collecte et envoie. Dashboard principal :
« Main radio status ». Les alertes partent sur Discord (`grafana/alerts/`).

Tous les points ont `instance="vps-9e1f5089"`. Les noms OTLP passent en
underscores, et les compteurs prennent le suffixe `_total` :
`awoo.live_stats.events` devient `awoo_live_stats_events_total`.

## Récapitulatif

| Dépôt | Métriques | Logs | Alertes |
|---|---|---|---|
| radio-config (serveur) | oui : machine, services, nginx, icecast, ssh | oui : journal de tous les services, nginx, icecast | oui |
| awoo-queen | oui, les plus complètes | oui, avec champs | oui |
| bot-telegram | oui (branche `feat/metriques-grafana`) | oui (journal) | oui : bot figé, redémarrages en boucle |
| admin-panel-backend | indirectes (vues par awoo-queen) | non (CloudWatch) | indirectes |
| admin-panel-front | non | non (Vercel) | non |
| hen-types | sans objet (bibliothèque de types) | | |

## radio-config : le serveur de diffusion

### Machine (`job="integrations/node_exporter"`, toutes les 60 s)

- CPU, mémoire, disque, réseau, charge : familles `node_*` (dashboards « Linux
  Node » de Grafana Cloud).
- État et redémarrages des services : `node_systemd_unit_state`,
  `node_systemd_service_restart_total`, `node_systemd_unit_start_time_seconds`
  pour awoo-queen, liquidsoap, liquidsoap-nightly-restart, restreamer, icecast2,
  nginx, ssh, alloy, bot-telegram-live, bot-telegram-program, fail2ban, tailscaled
  et certbot-renew.

```promql
node_systemd_unit_state{state="active", name=~"liquidsoap.service|awoo-queen.service"}
increase(node_systemd_service_restart_total[1h])
```

### Logs du journal (`job="integrations/node_exporter"`)

Une ligne de journal porte le label `service_name` : `liquidsoap`, `restreamer`
(avertissements et erreurs seulement), `icecast2`, `nginx`, `sshd`, `fail2ban`,
`bot-telegram-live`, `liquidsoap-nightly`, `tailscaled`, `kernel`… Il y a aussi
`level` (priorité du journal) et `unit`. Les logs d'awoo-queen n'y sont pas : ils
arrivent par OTLP (voir plus bas).

```logql
{service_name="liquidsoap"} |= "error"
{service_name="liquidsoap-nightly"} |= "action="
{service_name="fail2ban"} |= "Ban"
```

### nginx (`job="integrations/nginx"`)

- Logs d'accès (sauf les segments HLS réussis, trop nombreux) et logs d'erreur.
- Compteurs tirés des logs : `loki_process_custom_nginx_http_requests_total{endpoint, status_class, method}`,
  `loki_process_custom_nginx_http_response_bytes_total{endpoint}`,
  `loki_process_custom_nginx_error_log_lines_total{level}`.

```promql
rate(loki_process_custom_nginx_http_requests_total{endpoint="hls_segment"}[5m]) * 2
```

Ce calcul donne le nombre approximatif de spectateurs HLS : un lecteur demande
un segment toutes les 2 s.

### icecast2 (`job="integrations/icecast"`)

- Une ligne par session d'auditeur terminée, avec label `mount`, plus en
  métadonnées : IP, user agent, durée, code HTTP. Les requêtes d'admin, les
  `status-json` et la connexion de liquidsoap elle-même sont retirées.
- `error.log` : seulement les lignes `WARN` et `EROR`.
- Compteurs : `loki_process_custom_icecast_listener_sessions_total{mount}`,
  `loki_process_custom_icecast_listen_seconds_total{mount}` (temps d'écoute,
  compté à la fin de la session), `loki_process_custom_icecast_sent_bytes_total{mount}`,
  `loki_process_custom_icecast_error_log_lines_total{level}`.

```promql
sum by (mount) (increase(loki_process_custom_icecast_listen_seconds_total[1d])) / 3600
```

Ce calcul donne le nombre d'heures écoutées par jour et par flux.

```logql
sum by (user_agent) (count_over_time({service_name="icecast2", log_type="access"}[1d]))
```

Ce calcul donne les applications utilisées pour écouter.

### SSH

`loki_process_custom_ssh_auth_failures_total`, `loki_process_custom_ssh_auth_successes_total`.

### Alertes (`grafana/alerts/fluffradio-rules.yaml`)

Antenne (silence, file vide, awoo-queen ou serveur absent, service arrêté,
redémarrages en boucle, bot Telegram figé), planning, stockage, mémoire de
liquidsoap (RAM haute, OOM, redémarrage nocturne). Le détail et les seuils sont
dans `grafana/README.md`.

## awoo-queen (`job="awoo-queen"`, OTLP toutes les 30 s)

C'est la source la plus riche : awoo-queen sait ce que la radio est **censée**
faire. Il lit liquidsoap et icecast pour Grafana.

| Domaine | Métriques |
|---|---|
| Antenne | `awoo_air_source_info` (source à l'antenne : autodj, live, ncs, backup, blank), `awoo_air_starved`, `awoo_air_silent`, `awoo_live_silent`, `awoo_live_connected` |
| Programmation | `awoo_scheduler_lookahead_seconds` et sa cible, `awoo_scheduler_committed_items`, `awoo_scheduler_tracked_slots`, `awoo_scheduler_dry_run`, `awoo_decisions_total`, `awoo_media_played_total` |
| Planning | `awoo_schedule_polls_total`, `awoo_schedule_last_success_timestamp`, `awoo_schedule_last_contact_timestamp`, `awoo_schedule_held`, `awoo_schedule_applied_total` |
| Cache média | `awoo_media_pool_bytes`, `_files`, `_ceiling_bytes`, `awoo_media_downloads_total`, `awoo_media_evictions_total`, `awoo_storage_free_bytes`, `awoo_storage_total_bytes` |
| Liquidsoap | `awoo_liquidsoap_up`, `awoo_liquidsoap_memory_bytes`, `awoo_liquidsoap_uptime_seconds` |
| Icecast | `awoo_icecast_up`, `awoo_icecast_listeners`, `awoo_icecast_listener_peak`, `awoo_icecast_samplerate_hz`, `awoo_icecast_server_start_timestamp`, `awoo_icecast_stream_start_timestamp` |
| Son (console) | `awoo_audio_loudness_lufs{stage, window}`, `awoo_audio_peak_dbfs`, `awoo_audio_gain_reduction_db`, `awoo_audio_agc_gain_db`, `awoo_audio_bypass`, `awoo_audio_persistent` |
| Plateforme | `awoo_play_history_records_total{outcome}`, `awoo_play_history_pending`, `awoo_live_stats_events_total{outcome}` |
| Processus | `awoo_process_memory_bytes`, `awoo_process_cpu_percent`, `awoo_alarms_total` |

Logs : `{service_name="awoo-queen"}` avec, en métadonnées, les champs des
événements (`media_id`, `event_id`, `alarm`…).

```logql
{service_name="awoo-queen"} | alarm != ""
```

## bot-telegram (`job="integrations/bot-telegram"`, toutes les 30 s)

| Métrique | Sens |
|---|---|
| `bot_telegram_liquidsoap_up` | liquidsoap a répondu au dernier relevé |
| `bot_telegram_animator_connected` | un animateur est connecté |
| `bot_telegram_live_on_air` | le live Telegram est ouvert par le bot |
| `bot_telegram_last_tick_timestamp_seconds` | dernier relevé (alerte si plus de 2 min) |
| `bot_telegram_lives_total{action}` | lives ouverts (`opened`) et fermés (`closed`) |
| `bot_telegram_errors_total{step}` | erreurs : `tick`, `cleanup`, `program_post`, `program_refresh` |
| `bot_telegram_program_posts_total{kind}` | programmes publiés : `day`, `week`, `week_update` |

Logs : `{service_name="bot-telegram-live"}`.

## admin-panel-backend (AWS)

Aujourd'hui Grafana ne lit pas AWS : les logs des Lambdas sont dans CloudWatch.
Ce qu'on voit quand même, depuis awoo-queen :

- la plateforme répond : `awoo_schedule_last_success_timestamp` (alerte
  planning) ;
- l'historique de diffusion arrive : `awoo_play_history_pending`,
  `awoo_play_history_records_total{outcome="failed"}` ;
- les stats des lives arrivent : `awoo_live_stats_events_total{outcome="failed"}`.

Pour tout voir (erreurs, durée et nombre d'appels par Lambda, DynamoDB, API
Gateway, logs), il suffit d'**ajouter la source de données CloudWatch** dans
Grafana. Il n'y a pas de code à écrire :

1. AWS IAM : créer un utilisateur `grafana-readonly` avec la politique gérée
   `CloudWatchReadOnlyAccess`, puis une clé d'accès.
2. Grafana : Connections → Add data source → CloudWatch, région `eu-west-1`,
   et la clé de l'étape 1.
3. Importer un dashboard Lambda depuis grafana.com/dashboards (recherche « AWS Lambda »).

Coût : CloudWatch facture la lecture à environ 0,01 $ pour 1 000 métriques
demandées. Un dashboard rafraîchi toutes les 5 min, ouvert quelques heures par
mois, reste à quelques centimes. Éviter de laisser un onglet en rafraîchissement
automatique à 10 s.

## admin-panel-front (Vercel)

Rien n'arrive dans Grafana : l'envoi des logs de Vercel (« drains ») demande
l'offre Pro. Alternative gratuite : **Synthetic Monitoring** de Grafana Cloud
(déjà activé sur la stack). Ajouter deux vérifications HTTP toutes les 5 min,
depuis une sonde en Europe :

- `https://programmation.fluffradio.com/` répond 200 ;
- `GET /schedule/now` de l'API répond 200.

Ça fait environ 17 000 exécutions par mois, dans le quota gratuit. On voit alors
la disponibilité et le temps de réponse du panel et de l'API, avec une alerte si
l'un des deux tombe.

## hen-types

Bibliothèque de types partagée. Rien à surveiller à l'exécution.

## Déploiement de ce qui est nouveau

1. bot-telegram : `pip install -r requirements.txt` puis redémarrer
   `bot-telegram-live` (hors live). Le bot écoute sur `127.0.0.1:9465`.
2. Alloy : copier `alloy/config.alloy`, lancer `alloy validate`, puis
   `systemctl reload alloy`. Les logs d'icecast sont lisibles par tous
   (`0644`) : il n'y a pas de droit à ajouter.
3. Alertes : `python grafana/push-alerts.py`, **après** l'étape 1. Sinon la
   règle « bot Telegram figé » se déclenche faute de données.
