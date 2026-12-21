# Roadmap — TechnoPME Security Foundation

## Phase 0 — Cadrage

- [x] Créer la structure du projet
- [x] Initialiser Git
- [x] Finaliser le README
- [x] Finaliser la roadmap
- [ ] Créer les Rules of Engagement
- [ ] Créer l’inventaire des actifs
- [ ] Créer le registre des risques
- [ ] Créer le journal des changements
- [ ] Créer le journal quotidien

## Phase 1 — Conception réseau

- [ ] Définir les besoins de TechnoPME
- [ ] Définir les zones réseau
- [ ] Créer le plan d’adressage
- [ ] Créer la matrice des flux
- [ ] Créer le schéma réseau
- [ ] Documenter les choix d’architecture

## Phase 2 — Déploiement pfSense

- [ ] Créer les réseaux VMware
- [ ] Créer la VM pfSense
- [ ] Installer pfSense
- [ ] Assigner les interfaces
- [ ] Configurer les adresses IP
- [ ] Accéder au WebGUI
- [ ] Sécuriser l’accès administratif

## Phase 3 — DHCP, DNS et connectivité

- [ ] Déployer Windows Server
- [ ] Configurer l’adresse IP statique
- [ ] Préparer l’intégration à Active Directory
- [ ] Documenter le rôle futur du serveur
- [ ] Activer DHCP LAN_Users
- [ ] Activer DHCP LAN_Guests
- [ ] Configurer DNS Resolver
- [ ] Tester l’attribution d’IP
- [ ] Tester la résolution DNS
- [ ] Tester la connectivité

## Phase 4 — Pare-feu et segmentation

- [ ] Créer les alias
- [ ] Créer les règles de filtrage
- [ ] Activer la journalisation
- [ ] Tester les blocages inter-zones
- [ ] Tester les accès autorisés
- [ ] Documenter la matrice de flux

## Phase 5 — Windows 10

- [x] Créer la VM Windows 10
- [x] Installer Windows
- [x] Capturer l’état initial
- [x] Créer les comptes
- [x] Appliquer la politique de mots de passe
- [x] Durcir le système
- [x] Créer un script d’audit PowerShell
- [x] Sauvegarder et restaurer

## Phase 6 — Zone LAN_Servers (Ubuntu et Windows Server)
- [x] Alias et règles pfSense (LAN_SERVERS, MGMT_ADMIN)
- [x] Résolveur DNS et remplacements d'hôte (srv01, dc01)
- [x] Ubuntu : réseau statique, mises à jour, snapshot
- [x] Ubuntu : SSH par clé et durcissement
- [x] Ubuntu : UFW, Fail2ban, Auditd, script d'audit
- [x] Windows Server : déploiement, réseau, comptes, pare-feu, Defender
- [ ] Windows Server : RDP restreint (C5)
- [ ] Tests T-06, T-09 à T-12
- [ ] Collecte des journaux, manifeste SHA-256, log-analysis.md
- [ ] Documentation finale et commit

## Phase 7 — Supervision SOC (Wazuh)
- [x] VM TPME-MON01 (Ubuntu 26.04, 4 vCPU, VMnet5)
- [x] Règles pfSense FW-024 à FW-027, Host Override
- [x] Installation de Wazuh 4.14
- [ ] Validation des services et du dashboard (CAP-SIEM-003, CAP-SIEM-004)
- [ ] Snapshot « apres-wazuh »
- [ ] FW-028 et agents (Ubuntu, Windows Server, Windows 10)
- [ ] Durcissement de TPME-MON01
- [ ] Règles de détection et tableaux de bord

## Phase 8 — Gestion des vulnérabilités

- [ ] Créer la VM OpenVAS
- [ ] Installer OpenVAS/Greenbone
- [ ] Définir les cibles
- [ ] Réaliser un scan initial
- [ ] Identifier les vulnérabilités
- [ ] Appliquer les corrections
- [ ] Réaliser un scan final
- [ ] Comparer les résultats

## Phase 9 — Tests de sécurité contrôlés

- [ ] Valider les Rules of Engagement
- [ ] Définir les cas de test
- [ ] Réaliser la découverte réseau
- [ ] Scanner les services
- [ ] Tester les accès inter-VLAN
- [ ] Tester SSH, SMB et RDP
- [ ] Identifier les failles
- [ ] Corriger les failles
- [ ] Re-tester
- [ ] Documenter avant/après

## Phase 10 — Réponse aux incidents

- [ ] Définir les scénarios d’incident
- [ ] Rédiger les playbooks
- [ ] Simuler un incident
- [ ] Analyser les alertes
- [ ] Confiner
- [ ] Éradiquer
- [ ] Restaurer
- [ ] Rédiger un rapport d’incident

## Phase 11 — Sauvegarde et continuité

- [ ] Définir la stratégie de sauvegarde
- [ ] Sauvegarder Windows
- [ ] Sauvegarder Ubuntu
- [ ] Sauvegarder pfSense
- [ ] Tester les restaurations
- [ ] Vérifier l’intégrité
- [ ] Définir RPO/RTO

## Phase 12 — Rapport final

- [ ] Finaliser le schéma réseau
- [ ] Consolider les preuves
- [ ] Rédiger le rapport final
- [ ] Rédiger le résumé exécutif en anglais
- [ ] Créer la démo vidéo
- [ ] Publier le projet final