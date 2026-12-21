# Journal quotidien

## 2026-11-06

### Objectifs du jour
- Finaliser le README.
- Finaliser la roadmap.
- Créer les règles d’engagement.
- Créer l’inventaire des actifs.
- Créer le registre des risques.
- Créer les politiques de base.

### Réalisations
- Structure du dépôt créée.
- README finalisé.
- Roadmap finalisée.
- Politiques de cadrage créées.

### Difficultés
- Aucune difficulté majeure à ce stade.

### Prochaines étapes
- Créer les réseaux VMware isolés.
- Déployer pfSense.
- Configurer les interfaces réseau.

## 2026-11-09 — Phase 1

### Objectifs
- Créer les réseaux VMware isolés.
- Désactiver le DHCP VMware.
- Documenter les sous-réseaux.
- Préparer l’intégration de Windows Server.

### Réalisations
- Création de VMnet2 à VMnet5.
- Configuration des sous-réseaux.
- Désactivation du DHCP VMware.
- Documentation des réseaux.

### Difficultés
- Aucune difficulté majeure.

### Prochaines étapes
- Déployer pfSense.
- Configurer les interfaces.
- Attribuer les IP.
- Préparer Windows Server.

## 2026-11-10 — Phase 2

### Réalisations
- VM TPME-FW01 installée, 5 interfaces assignées et activées.
- WebGUI accessible depuis l'hôte via MGMT_ADMIN.
- Assistant de configuration terminé.

### Difficultés
- Ping KO : em1 reliée au mauvais VMnet. Diagnostic par tcpdump puis lecture du .vmx.

### Prochaines étapes
- DHCP sur LAN_USERS et LAN_GUESTS, DNS Resolver, règles de pare-feu.

## 2026-11-11 — Phase 3

### Réalisations
- DHCP activé sur LAN_USERS et LAN_GUESTS.
- DNS Resolver configuré.
- VM Windows 10 rattachée à LAN_USERS, IP 192.168.10.50 obtenue par DHCP.
- Tests ping, DNS, HTTPS validés.
- Captures Wireshark : DHCP, DNS, ICMP, HTTPS.

### Difficultés
- Erreur DNS Resolver (Localhost obligatoire).

### Prochaines étapes
- Phase 4 : alias, règles de pare-feu, journalisation, tests de blocage entre zones.
- Supprimer la règle temporaire de LAN_USERS.

## 2026-11-11 — Phase 4

### Réalisations
- Alias créés (réseaux privés, hôte admin, zone serveurs, ports).
- Règles créées sur LAN_USERS, LAN_GUESTS et MGMT_ADMIN.
- « Default allow » désactivées sur MGMT_ADMIN.
- Tests de blocage (serveurs, invités, administration) et d'autorisation (DNS, HTTPS) validés.
- Logs du pare-feu consultés.

### Difficultés
- Règles saisies avec des erreurs, corrigées une par une.
- Carte NAT de la VM Windows 10 qui contournait le pare-feu.

### Prochaines étapes
- Packet Capture pfSense et capture Wireshark filtrée (CAP-PF-026 et 027).
- Rangement des captures de la Phase 3.
- Phase 5 : durcissement de Windows 10.
## 2026-11-28 — Phase 5

### Objectifs
- Finaliser SMBv1.
- Configurer Defender.
- Activer le pare-feu.
- Appliquer les mises à jour.
- Créer le script d’audit.
- Tester les contrôles.

### Réalisations
- SMBv1 vérifié.
- Defender configuré.
- Pare-feu activé.
- Mises à jour vérifiées.
- Script d’audit créé.
- Tests réalisés.

### Difficultés
- Aucune difficulté majeure.

### Prochaines étapes
- Déployer Ubuntu Server.
- Durcir Ubuntu.
- Déployer Wazuh.
## 2026-12-04 — Phase 6 : règles de la zone LAN_Servers

### Objectifs
- Définir les alias et règles de LAN_SERVERS et MGMT_ADMIN.
- Rendre le DNS et les mises à jour disponibles pour les serveurs.

### Réalisations
- Alias SRV_HOSTS, ADMIN_HOSTS (corrigé en 192.168.100.5), WAZUH_MANAGER, WAZUH_PORTS, WEB_PORTS.
- Règles FW-014 à FW-020 (LAN_SERVERS), FW-012 et FW-021 (MGMT_ADMIN).
- Résolveur DNS étendu aux quatre interfaces internes ; remplacements d'hôte tpme-srv01 et tpme-dc01.

### Difficultés
- Résolution DNS en échec depuis Ubuntu (ISS-007).
- Poste d'administration sans DNS ni Internet : FW-022 et FW-023 ajoutées (ISS-009).

### Décisions
- Les remplacements d'hôte tpme-mon01, tpme-vuln01 et tpme-fw01 sont différés tant que les adresses réelles ne sont pas confirmées.

## 2026-12-XX — Phase 6 : durcissement d'Ubuntu Server (TPME-SRV01)

### Réalisations
- Réseau statique 192.168.20.11/24 vérifié ; mises à jour complètes ; snapshot « avant-durcissement ».
- Authentification SSH par clé (ed25519 avec passphrase), puis durcissement via 00-technopme-hardening.conf.
- UFW (SSH depuis 192.168.100.5 uniquement), Fail2ban, Auditd (5 règles), script d'audit.

### Difficultés
- Fail2ban ne bannissait pas (ISS-008) : valeurs déplacées dans jail.d/technopme.local.

### Pratiques opérationnelles retenues
- Contrôler le nom d'hôte avant toute commande sudo.
- Garder la console VMware comme accès hors bande avant chaque durcissement.
- Ordre des opérations : clé SSH avant désactivation du mot de passe, règle UFW avant activation, test de session avant désactivation des comptes administrateur.

## 2026-12-XX — Phase 6 : Windows Server (TPME-DC01)

### Réalisations
- Windows Server 2025 Datacenter Evaluation (build 26100) ; 192.168.20.10/24 ; DNS et HTTPS validés.
- Compte tpme.srvadmin créé ; Administrator et AKPA OWESS désactivés après test de session.
- Pare-feu (trois profils, LogBlocked), SMBv1 désactivé, Defender actif.

### Difficultés
- Arrêt brutal de l'hôte (coupure de courant) : VM recréée (ISS-011).

### Décisions
- Édition Datacenter Evaluation conservée, expiration à 180 jours inscrite au registre des risques.

## 2026-12-18 — Phase 6 : consolidation de la documentation

### Réalisations
- Collecte des journaux et des configurations effectives, manifeste SHA-256.
- Mise à jour du registre des risques, de l'inventaire et des règles pfSense.

### Restant avant clôture
- C5 (RDP restreint), tests T-06 et T-09 à T-12, captures CAP-SRV-007 à CAP-SRV-010, CAP-LIN-008.
- Vérifier la cause racine de l'incident Fail2ban.
## 2026-12-XX — Phase 7 : déploiement de Wazuh

### Réalisations
- VM TPME-MON01 (Ubuntu 26.04 LTS, 4 vCPU) sur VMnet5, IP 192.168.100.10.
- IP MGMT_ADMIN de pfSense en statique ; règles FW-024 à FW-027 ; Host Override tpme-mon01.
- Wazuh 4.14 installé (manager, indexer, dashboard) ; snapshot « avant-wazuh ».

### Décisions
- Ressources hôte limitées : validation et agents repris dès que la machine le permet.

### Restant
- Validation des services et du dashboard, snapshot « apres-wazuh », agents, FW-028, durcissement de TPME-MON01.