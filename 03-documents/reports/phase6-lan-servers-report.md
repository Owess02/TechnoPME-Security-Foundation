# Phase 6 : Sécurisation de la zone serveurs (LAN_Servers)

Auteur : AKPA SALOMON OWESS
Période : 2026-12-04 au 2026-12-18
Périmètre : laboratoire isolé TechnoPME (VMware). Aucun système tiers n'est ciblé.

## 1. Introduction

Cette phase déploie et sécurise la zone serveurs de TechnoPME : un serveur Linux
(TPME-SRV01, Ubuntu Server) et un serveur Windows (TPME-DC01, Windows Server 2025),
administrés uniquement depuis la zone MGMT_Admin. Objectifs : réduire la surface
d'attaque, isoler la zone serveurs du reste du réseau, rendre les actions
d'administration traçables et vérifier chaque contrôle par un test.

Résultat : 13 tests de validation sur 13 réussis, avec preuves datées.

## 2. Infrastructure et pratiques

### 2.1 Contrôle des flux (pfSense)
- Règles FW-014 à FW-020 sur LAN_Servers : DNS, mises à jour (destination hors
  réseaux privés), NTP, flux Wazuh anticipé, isolation vers utilisateurs, invités
  et administration.
- Règles FW-012 et FW-021 à FW-023 sur MGMT_Admin : SSH limité à Ubuntu, RDP limité
  à Windows Server, DNS et Web pour le poste d'administration. Refus par défaut
  conservé en bas de pile.
- Alias (SRV_HOSTS, ADMIN_HOSTS, WAZUH_MANAGER, WAZUH_PORTS, WEB_PORTS) : règles
  lisibles et extensibles sans réécriture.
- Journalisation activée sur les règles sensibles.

### 2.2 Ubuntu Server (TPME-SRV01, 192.168.20.11)
- SSH : authentification par clé ed25519 protégée par passphrase, connexion root
  interdite, mot de passe interdit, AllowUsers, MaxAuthTries 3.
- UFW : refus entrant par défaut, SSH autorisé uniquement depuis le poste
  d'administration (192.168.100.5).
- Fail2ban : 3 essais, bannissement de 15 minutes. Bannissement et débannissement
  validés par test.
- Auditd : 5 règles de surveillance (identités, sudoers, configuration SSH,
  pare-feu). Les actions réussies et refusées sont journalisées.
- Script d'audit Bash : rapports Markdown et HTML horodatés.

### 2.3 Windows Server (TPME-DC01, 192.168.20.10)
- Windows Server 2025 Datacenter Evaluation (build 26100), IP statique.
- Moindre privilège : un seul compte administrateur actif (tpme.srvadmin), après
  test de session. Comptes par défaut désactivés.
- Pare-feu actif sur les trois profils avec journalisation des blocages. SMBv1
  désactivé. Defender actif.
- RDP : NLA activé, accès limité par pare-feu à l'adresse du poste d'administration.
- Active Directory non déployé : prévu au Trimestre 2.

### 2.4 Défense en profondeur
Chaque accès administratif est filtré deux fois : par pfSense, puis par le pare-feu
de l'hôte (UFW ou Pare-feu Windows). Un contournement d'une couche ne suffit pas.

### 2.5 Validation
| Domaine | Test | Résultat |
|---|---|---|
| Ubuntu | DNS, mises à jour, SSH par clé | Réussi |
| Ubuntu | SSH par mot de passe, SSH root | Refusés |
| Ubuntu | Bannissement Fail2ban | Déclenché, puis levé |
| Ubuntu | Journalisation Auditd (succès et refus) | Événements capturés |
| Réseau | Windows 10 vers SSH Ubuntu et RDP Windows Server | Bloqués, visibles dans les journaux pfSense |
| Réseau | Serveurs vers utilisateurs et administration | Bloqués, visibles dans les journaux pfSense |
| Windows Server | RDP depuis le poste d'administration | Réussi |
| Windows Server | DNS et HTTPS | Réussis |

## 3. Difficultés rencontrées

| Difficulté | Diagnostic | Résolution |
|---|---|---|
| Échecs DNS récurrents sur les serveurs et Kali | Méthode par élimination : DNSSEC, règles clientes et UFW écartés. Capture WAN : le bail DHCP du WAN pfSense était perdu | Renouvellement du WAN et redémarrage de pfSense. Règles temporaires de dépannage supprimées |
| Fail2ban ne bannissait pas | Valeurs actives différentes de la configuration visée | Configuration placée dans jail.d, valeurs effectives vérifiées |
| Règle FW-018 mal paramétrée | Relecture : destination « address » au lieu de « subnets » | Règle corrigée |
| Poste d'administration sans DNS ni Internet | Aucune règle d'autorisation sur MGMT_Admin | Ajout de FW-022 et FW-023 |
| Coupure de courant et arrêt brutal de l'hôte | VM Windows Server en récupération | Redéploiement propre. Snapshots et commits fréquents adoptés |

## 4. Conclusion

La zone serveurs est isolée, administrable uniquement depuis MGMT_Admin et
journalisée. Risques résiduels : licence d'évaluation Windows Server de 180 jours,
absence de supervision centralisée, hôte sans alimentation de secours.
Étape suivante : supervision Wazuh des trois systèmes, analyse de vulnérabilités,
tests d'intrusion contrôlés et réponse à incident.