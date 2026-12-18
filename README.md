# Elastic integrations : Infrastructure, databases and application servers

10 intégrations Elastic Agent / Fleet pour la virtualisation, les équipements réseau, les bases de données et les serveurs d'applications, prêtes à installer sur une stack Elastic.
Ce dépôt fait partie d'un ensemble de 8 dépôts par famille (liste en bas de page).

> ⚠️ Statut : version 0.1.0, contribution personnelle réalisée avec l'aide de l'IA. Chaque intégration est proposée à Elastic dans une PR sur [elastic/integrations](https://github.com/elastic/integrations) ; aucune n'est encore acceptée. Les tests `elastic-package` sur une stack réelle n'ont tourné que pour `webex`.

## Installer

Les paquets construits (`<nom>.zip` + `all-integrations.zip`) sont publiés dans la [release *latest*](../../releases/latest), reconstruite par GitHub Actions à chaque push sur `main`.

**Une seule intégration (interface Kibana)** : *Integrations → Upload integration*, puis choisir `<nom>.zip`.

**Toutes, ou une sélection (API Fleet)** :

```bash
export KIBANA_URL=https://mon-kibana:5601
export KIBANA_API_KEY=<clé API avec droits Fleet / Integrations>
./install.sh all
./install.sh proxmox nutanix
```

**Développeurs** : `cd packages/<nom> && elastic-package build`, puis `elastic-package install` sur une stack locale.
Le workflow *test-package* (Actions → Run workflow) lance les tests `elastic-package` d'un package sur une stack Elastic éphémère.

## Intégrations

| Package | Titre | Description | Kibana | PR Elastic |
|---|---|---|---|---|
| `proxmox` | Proxmox VE | Collect cluster tasks and the cluster log from Proxmox Virtual Environment with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23173](https://github.com/elastic/integrations/pull/23173) |
| `nutanix` | Nutanix Prism Central | Collect alerts and audit events from Nutanix Prism Central with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23175](https://github.com/elastic/integrations/pull/23175) |
| `hyperv` | Microsoft Hyper-V | Collect Hyper-V VM management and worker events from the Windows event log with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23167](https://github.com/elastic/integrations/pull/23167) |
| `cisco_catalyst_center` | Cisco Catalyst Center | Collect audit logs and assurance issues from Cisco Catalyst Center (formerly DNA Center) with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23164](https://github.com/elastic/integrations/pull/23164) |
| `mikrotik` | MikroTik RouterOS | Collect syslog from MikroTik RouterOS devices (firewall, logins, DHCP, configuration changes) with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23174](https://github.com/elastic/integrations/pull/23174) |
| `unifi` | Ubiquiti UniFi | Receive UniFi Network SIEM events (CEF) and UniFi gateway firewall logs over syslog with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23194](https://github.com/elastic/integrations/pull/23194) |
| `vmware_avi` | VMware NSX Advanced Load Balancer (Avi) | Receive NSX Advanced Load Balancer (Avi) application/WAF logs and controller events over syslog with Elastic Agent. | `^9.4.0` | [#23195](https://github.com/elastic/integrations/pull/23195) |
| `neo4j` | Neo4j | Collect security and query logs from Neo4j with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23176](https://github.com/elastic/integrations/pull/23176) |
| `aws_documentdb` | Amazon DocumentDB | Collect Amazon DocumentDB audit logs from CloudWatch Logs with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23171](https://github.com/elastic/integrations/pull/23171) |
| `azure_sql` | Azure SQL Database Auditing | Collect Azure SQL Database and Managed Instance audit logs through Azure Event Hubs with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23166](https://github.com/elastic/integrations/pull/23166) |

## À venir

Intégrations retenues pour cette famille dans le [lot 3 (décision Go / No-Go)](https://github.com/zmour/elastic-integrations/blob/main/docs/lot3-go-no-go.md), pas encore construites :

| Package | Produit | Décision | Preuve de demande |
|---|---|---|---|
| `sap_security_audit` | SAP NetWeaver Security Audit Log | APPROVE | Issue elastic #13788 ; Sentinel (SAP) ; Google SecOps (SAP) |
| `onapsis` | Onapsis Platform | APPROVE | Sentinel (Defend + Platform) ; Google SecOps |
| `jboss_wildfly` | JBoss EAP / WildFly | APPROVE | Sentinel (JBoss) ; Datadog (jboss_wildfly) |
| `marklogic` | MarkLogic Server | APPROVE | Sentinel (MarkLogicAudit) ; Datadog |
| `aerospike` | Aerospike | REDESIGN | Issue elastic #9344 ; Datadog |
| `securitybridge` | SecurityBridge | APPROVE (réserve) | Sentinel (SecurityBridge App) |

Lot 4 ([décision Go / No-Go détaillée](docs/lot4-go-no-go.md)) :

| Package | Produit | Décision | Preuve de demande |
|---|---|---|---|
| `bind9` | ISC BIND 9 | APPROVE | Discuss : plusieurs fils ; Sentinel ISC Bind ; Datadog ; Google SecOps |
| `synology` | Synology DSM | APPROVE | Discuss « send synology device logs to elk » ; Google SecOps : parser Synology |
| `truenas` | TrueNAS | APPROVE | Google SecOps TRUENAS |
| `pihole` | Pi-hole | APPROVE | Discuss « Use Elasticsearch with PiHole DNS » ; guide SANS ISC ; Datadog |
| `clickhouse` | ClickHouse | APPROVE | Datadog clickhouse ; Google SecOps CLICKHOUSE |
| `rancher` | Rancher | APPROVE | Google SecOps RANCHER_API_AUDIT_LOG |
| `hashicorp_consul` | HashiCorp Consul | APPROVE | Datadog consul |
| `varnish` | Varnish Cache | APPROVE | Datadog varnish ; Google SecOps VARNISH_CACHE |
| `lighttpd` | lighttpd | APPROVE | Datadog lighttpd |
| `solr` | Apache Solr | APPROVE | Datadog solr |
| `openstack` | OpenStack (audit CADF) | APPROVE | Datadog openstack |
| `trino` | Trino / Presto | APPROVE | Datadog presto |
| `caddy` | Caddy | RESERVE | Preuve faible ; JSON lisible par Custom Logs (risque de couverture générique) |
| `adguard` | AdGuard Home | HOLD | Preuve de demande à trouver |
| `openwrt` | OpenWrt | HOLD | Preuve de demande à trouver |

## Autres familles

- [elastic-identity-integrations](https://github.com/zmour/elastic-identity-integrations) : les sources d'identité, d'IAM et de PAM
- [elastic-threat-intel-integrations](https://github.com/zmour/elastic-threat-intel-integrations) : la threat intelligence, la déception et la surface d'attaque
- [elastic-cloud-saas-integrations](https://github.com/zmour/elastic-cloud-saas-integrations) : les plateformes cloud, le CNAPP et l'audit des applications SaaS
- [elastic-devsecops-integrations](https://github.com/zmour/elastic-devsecops-integrations) : le CI/CD, la sécurité du code, les dépôts d'artefacts et les passerelles d'API
- [elastic-data-protection-integrations](https://github.com/zmour/elastic-data-protection-integrations) : la sauvegarde et le stockage
- [elastic-endpoint-email-integrations](https://github.com/zmour/elastic-endpoint-email-integrations) : les postes, les mobiles, la messagerie et la sensibilisation
- [elastic-network-security-integrations](https://github.com/zmour/elastic-network-security-integrations) : les pare-feu, proxys, NDR, VPN et la micro-segmentation

## Licence

Elastic License 2.0 (`source.license` de chaque manifest).
