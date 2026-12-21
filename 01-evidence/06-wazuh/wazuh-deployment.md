# Déploiement Wazuh — TPME-MON01 (Phase 7)

## Objectif
Centraliser la détection et la supervision des machines de TechnoPME (SIEM/XDR).

## Architecture
| Élément | Valeur |
|---|---|
| VM | TPME-MON01 |
| Système | Ubuntu 26.04 LTS |
| Ressources | 4 vCPU / [X] Go RAM / [Y] Go disque |
| Réseau | VMnet5 (MGMT_ADMIN), 192.168.100.10/24, passerelle et DNS 192.168.100.1 |
| Logiciel | Wazuh 4.14 (manager, indexer, dashboard), installation tout-en-un par l'assistant |
| Accès | Dashboard https://192.168.100.10 et SSH depuis 192.168.100.5 (FW-027) |
| Secrets | Mot de passe administrateur conservé dans le gestionnaire de mots de passe, hors dépôt |

## Flux pfSense associés
| ID | Source | Destination | Port | Rôle | État |
|---|---|---|---|---|---|
| FW-024 | WAZUH_MANAGER | MGMT_ADMIN address | 53 | DNS | En place |
| FW-025 | WAZUH_MANAGER | MGMT_ADMIN address | 123/UDP | NTP | En place |
| FW-026 | WAZUH_MANAGER | !NET_PRIVATE | WEB_PORTS | Téléchargements, mises à jour | En place |
| FW-027 | ADMIN_HOSTS | WAZUH_MANAGER | 22, 443 | Administration | En place |
| FW-017 | SRV_HOSTS | WAZUH_MANAGER | WAZUH_PORTS | Agents des serveurs | En place (Phase 6) |
| FW-028 | LAN_USERS (poste Windows 10) | WAZUH_MANAGER | 1514, 1515 | Agent Windows 10 | À créer |

## État de validation
| Contrôle | État | Preuve |
|---|---|---|
| VM déployée, IP statique | Fait | CAP-SIEM-001 |
| Règles FW-024 à FW-027 | Fait | CAP-SIEM-002 |
| Installation Wazuh terminée | Fait | — |
| Services actifs, ports en écoute | En attente | CAP-SIEM-003 |
| Dashboard accessible depuis Kali | En attente | CAP-SIEM-004 |
| Snapshot « apres-wazuh » | En attente | — |
| Agents (Ubuntu, Windows Server, Windows 10) | En attente | — |
| Durcissement de TPME-MON01 | En attente | — |

## Déviations
- Ubuntu 26.04 LTS au lieu de 24.04, seule version documentée pour Wazuh 4.14.
- IP de l'interface MGMT_ADMIN de pfSense fixée en statique (192.168.100.1).

## Points ouverts
Voir `issues.md` et `project-roadmap.md`.