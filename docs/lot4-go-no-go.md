# Lot 4 : décision Go / No-Go (infrastructure)

Candidats évalués le 18/12/2026 avec la matrice Go / No-Go : absents du catalogue Elastic (525 packages) et sans PR ouverte sur elastic/integrations (404 PR vérifiées). 12 retenu(s) (APPROVE), 3 en réserve ou en attente de preuve. Aucune intégration n'est encore construite.

| Package | Produit | Décision | Preuve de demande | Collecte envisagée | Lien de preuve |
|---|---|---|---|---|---|
| `bind9` | ISC BIND 9 | APPROVE | Discuss : plusieurs fils ; Sentinel ISC Bind ; Datadog ; Google SecOps | filestream / syslog : queries, security, xfer | [lien](https://discuss.elastic.co/t/ingest-dns-queries-into-elk-from-dozens-of-bind9-server/342546) |
| `synology` | Synology DSM | APPROVE | Discuss « send synology device logs to elk » ; Google SecOps : parser Synology | syslog : connexions, fichiers, admin | [lien](https://discuss.elastic.co/t/how-to-send-synology-device-logs-to-elk/269555) |
| `truenas` | TrueNAS | APPROVE | Google SecOps TRUENAS | syslog : audit SMB + middleware | [lien](https://docs.cloud.google.com/chronicle/docs/reference/default-parsers) |
| `pihole` | Pi-hole | APPROVE | Discuss « Use Elasticsearch with PiHole DNS » ; guide SANS ISC ; Datadog | filestream pihole.log + CEL API stats | [lien](https://discuss.elastic.co/t/howto-use-elasticsearch-with-pihole-dns/157240) |
| `clickhouse` | ClickHouse | APPROVE | Datadog clickhouse ; Google SecOps CLICKHOUSE | filestream : logs serveur + query_log | [lien](https://docs.datadoghq.com/integrations/clickhouse/) |
| `rancher` | Rancher | APPROVE | Google SecOps RANCHER_API_AUDIT_LOG | filestream : audit log API | [lien](https://docs.cloud.google.com/chronicle/docs/reference/default-parsers) |
| `hashicorp_consul` | HashiCorp Consul | APPROVE | Datadog consul | filestream : audit + logs agent | [lien](https://docs.datadoghq.com/integrations/consul/) |
| `varnish` | Varnish Cache | APPROVE | Datadog varnish ; Google SecOps VARNISH_CACHE | filestream : varnishncsa | [lien](https://docs.datadoghq.com/integrations/varnish/) |
| `lighttpd` | lighttpd | APPROVE | Datadog lighttpd | filestream : access / error | [lien](https://docs.datadoghq.com/integrations/lighttpd/) |
| `solr` | Apache Solr | APPROVE | Datadog solr | filestream : solr.log | [lien](https://docs.datadoghq.com/integrations/solr/) |
| `openstack` | OpenStack (audit CADF) | APPROVE | Datadog openstack | filestream : Keystone / Nova (CADF) | [lien](https://docs.datadoghq.com/integrations/openstack/) |
| `trino` | Trino / Presto | APPROVE | Datadog presto | filestream : http-request + event listener | [lien](https://docs.datadoghq.com/integrations/presto/) |
| `caddy` | Caddy | RESERVE | Preuve faible ; JSON lisible par Custom Logs (risque de couverture générique) | filestream JSON | — |
| `adguard` | AdGuard Home | HOLD | Preuve de demande à trouver | filestream querylog | — |
| `openwrt` | OpenWrt | HOLD | Preuve de demande à trouver | syslog | — |
