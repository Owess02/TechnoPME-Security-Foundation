# Journal des changements

| Date | Composant | Modification | Justification | Test de validation | Preuve |
|---|---|---|---|---|---|
| 2026-11-06 | Projet | Initialisation du dépôt | Mise en place du cadre de travail | Structure créée | `README.md` |
| 2026-11-06 | Documentation | Création des politiques de cadrage | Définir le périmètre et les règles | Fichiers créés | `03-documents/policies/` |
| 2026-11-09 | Architecture | Ajout de Windows Server au périmètre | Préparer les services d’entreprise | Mise à jour du plan d’adressage | `README.md`, `asset-inventory.md` |
| 2026-11-09 | VMware | Création de VMnet2 à VMnet5 | Segmentation TechnoPME | Vérification Virtual Network Editor | `01-evidence/01-vmware/` |
| 2026-11-10 | pfSense | Déploiement de TPME-FW01 | Mise en place du pare-feu central | 5 interfaces actives avec IP | `01-evidence/03-pfsense/` |
| 2026-11-11 | pfSense | Activation DHCP (LAN_USERS, LAN_GUESTS) et DNS Resolver | Fournir les services réseau de base | Tests DHCP/DNS | `01-evidence/03-pfsense/` |
| 2026-11-11 | pfSense | Règle temporaire Pass any sur LAN_USERS | Permettre les tests de connectivité | Tests ping/DNS/HTTPS | `01-evidence/03-pfsense/` |
| 2026-11-11 | Windows 10 | Rattachement de la VM existante à LAN_USERS | Premier poste client | Tests connectivité et Wireshark | `01-evidence/04-windows/` |
| 2026-11-11 | pfSense | Alias et règles de pare-feu (LAN_USERS, LAN_GUESTS, MGMT_ADMIN) | Segmentation et refus par défaut | Tests de blocage et d'autorisation | `01-evidence/03-pfsense/` |
| 2026-11-11 | pfSense | Désactivation des règles « Default allow LAN to any » | Appliquer le refus par défaut | Accès WebGUI vérifié | `01-evidence/03-pfsense/` |
| 2026-11-28 | Windows 10 | Finalisation du durcissement | Réduction de la surface d’attaque | Tests de validation | `01-evidence/04-windows/` |
| Date | Composant | Modification | Justification | Test de validation | Preuve |
|---|---|---|---|---|---|
| 2026-12-04 | pfSense | Alias SRV_HOSTS, WAZUH_MANAGER, WAZUH_PORTS, WEB_PORTS ; ADMIN_HOSTS corrigé (192.168.100.5) | Éviter le conflit avec l'IP de Wazuh | Contrôle des alias | CAP-FWS-001 |
| 2026-12-04 | pfSense | Règles FW-014 à FW-020 sur LAN_SERVERS | DNS, mises à jour, NTP, Wazuh et isolation de la zone | Tests DNS, apt, blocages | CAP-FWS-002 |
| 2026-12-04 | pfSense | FW-012 restreinte à 192.168.20.11:22 ; FW-021 (RDP 192.168.20.10:3389) | Moindre privilège pour l'administration | SSH autorisé, RDP à valider | CAP-FWS-003 |
| 2026-12-XX | pfSense | FW-022 (DNS) et FW-023 (Web) pour ADMIN_HOSTS | Poste d'administration sans DNS ni Internet (hors plan initial) | Résolution et accès Web depuis Kali | CAP-FWS-00X |
| 2026-12-XX | pfSense | Correction de FW-018 (LAN_USERS subnets au lieu de address) | Erreur détectée à la relecture | Revue des règles | CAP-FWS-00X |
| 2026-12-XX | pfSense | Résolveur DNS sur les 4 interfaces internes ; remplacements tpme-srv01 et tpme-dc01 | Résolution des noms de serveurs | Requêtes depuis Kali | CAP-FWS-004 |
| 2026-12-XX | pfSense | Suppression de la règle TEMP-DNS-UBUNTU et de l'alias TEMP_DNS_OUT | Règle temporaire de diagnostic | Revue des règles | CAP-FWS-00X |
| 2026-12-XX | Ubuntu | Mise à jour complète, noyau 7.0.0-14 vers 7.0.0-48, snapshot « avant-durcissement » | Base saine avant durcissement | uname, apt | CAP-LIN-001 à 003 |
| 2026-12-XX | Ubuntu | Authentification SSH par clé ed25519 | Remplacer le mot de passe | Connexion par clé | CAP-LIN-004 |
| 2026-12-XX | Ubuntu | 00-technopme-hardening.conf (root non, mot de passe non, MaxAuthTries 3, AllowUsers tpmeadmin) | Réduire la surface d'attaque SSH | sshd -T, refus mot de passe et root | CAP-LIN-005, 006 |
| 2026-12-XX | Ubuntu | UFW : deny incoming, SSH depuis 192.168.100.5 uniquement | Défense en profondeur | ufw status, accès autorisé et refusé | CAP-LIN-007 |
| 2026-12-XX | Ubuntu | Fail2ban via jail.d/technopme.local (3 essais, 15 min) | jail.local non appliqué | Bannissement et débannissement | CAP-LIN-009 |
| 2026-12-XX | Ubuntu | Auditd : 5 règles de surveillance | Traçabilité des fichiers sensibles | ausearch | CAP-LIN-010, 011 |
| 2026-12-XX | Ubuntu | Script technopme_security_audit.sh | Audit répétable | Rapports MD et HTML | CAP-LIN-012 |
| 2026-12-XX | Windows Server | Déploiement TPME-DC01 (2025 Datacenter Evaluation, build 26100), IP 192.168.20.10/24 | Futur contrôleur de domaine | ipconfig, nslookup, HTTPS | CAP-SRV-004, 005 |
| 2026-12-XX | Windows Server | Compte tpme.srvadmin ; Administrator et AKPA OWESS désactivés ; pare-feu, SMBv1, Defender | Moindre privilège | Test de session, Get-NetFirewallProfile | CAP-SRV-006 |
| 2026-12-XX | Windows Server | RDP avec NLA, limité à 192.168.100.5 | Administration restreinte | T-11, T-12 (en attente) | CAP-SRV-008, 009 |
| 2026-12-18 | Preuves | Collecte des journaux et configurations, manifeste SHA-256 | Traçabilité des tests | Contrôle d'intégrité | `01-evidence/` || 2026-12-XX | pfSense | IP MGMT_ADMIN fixée en statique (192.168.100.1) | Stabilité des clients statiques | Accès à la VM Wazuh | CAP-SIEM-002 |
| 2026-12-XX | pfSense | Règles FW-024 à FW-027 sur MGMT_ADMIN ; Host Override tpme-mon01 | DNS, NTP, téléchargements et administration de la VM Wazuh | Installation réussie | CAP-SIEM-002 |
| 2026-12-XX | TPME-MON01 | Création de la VM (Ubuntu 26.04, 4 vCPU), snapshot « avant-wazuh » | Plateforme de supervision | Démarrage et réseau | CAP-SIEM-001 |
| 2026-12-XX | TPME-MON01 | Installation de Wazuh 4.14 (manager, indexer, dashboard) | SIEM/XDR | Validation des services en attente | CAP-SIEM-003 (à faire) |