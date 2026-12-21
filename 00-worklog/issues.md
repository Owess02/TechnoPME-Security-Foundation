# Registre des problèmes

| ID | Date | Composant | Problème | Cause probable | Solution | Statut |
|---|---|---|---|---|---|---|
| ISS-001 | 2026-11-06 | Projet | Structure initiale à organiser | Absence de modèle de projet | Création d’une arborescence standardisée | Résolu |
| ISS-002 | 2026-11-09 | VMware | DHCP VMware actif par défaut | Configuration initiale | Désactivation manuelle | Résolu |
| ISS-003 | 2026-11-10 | pfSense | Aucune communication hôte/VM vers pfSense (ping KO) | Carte em1 reliée à VMnet2 au lieu de VMnet5 (vérifié dans le .vmx) | Réaffectation des cartes réseau dans VMware | Résolu |
| ISS-004 | 2026-11-11 | DNS Resolver | Erreur à la sauvegarde : Localhost ou All requis | Interface Localhost désélectionnée alors que pfSense utilise son propre résolveur | Réactivation de Localhost dans Network Interfaces | Résolu |
| ISS-005 | 2026-11-11 | pfSense | Règles de pare-feu mal configurées (inversion « ! » sur FW-001 et FW-006, FW-003 en Pass, destination de FW-012 et FW-013 intervertie) | Erreurs de saisie dans le formulaire des règles | Correction règle par règle et relecture des listes | Résolu |
| ISS-006 | 2026-11-11 | Windows 10 | Test de navigation non concluant : carte NAT de la VM contournait pfSense | Deuxième carte réseau en NAT | Suppression de la carte NAT | Résolu |
| ISS-007 | 2026-11-28 | Windows 10 | [Décrire le problème réel] | [Cause réelle] | [Solution réelle] | [Statut réel] |
| 8 | Ubuntu 26.04 LTS pour TPME-MON01 (documentation Wazuh 4.14 jusqu'à 24.04) | Compatibilité non garantie | risk-register.md (RSK-010) |
| 9 | IP MGMT_ADMIN de pfSense fixée en statique | Aucun | change-log.md |

| RSK-010 | Wazuh 4.14 sur un système non listé par l'éditeur | Instabilité, absence de support | Moyenne | Moyen | Validation fonctionnelle (services, ingestion), snapshots, repli sur Ubuntu 24.04 | Moyen |
| RSK-011 | Ressources de l'hôte limitées | Exécution simultanée des VM restreinte | Moyenne | Moyen | Démarrage sélectif des VM, snapshots | Moyen |
## Incidents

| ID | Date | Composant | Problème | Cause | Résolution | Statut | Preuve |
|---|---|---|---|---|---|---|---|
| ISS-007 | 2026-12-XX | pfSense / WAN | SERVFAIL récurrent sur les noms publics depuis Ubuntu et Kali | Perte du bail DHCP WAN (VMnet8/NAT) : WAN up, DHCP down, passerelle en attente, 100 % de perte vers 1.1.1.1. Écartés : DNSSEC (+cdflag), règles clientes, UFW | Redémarrage des services VMware, Renew WAN, redémarrage pfSense. Règle TEMP-DNS-UBUNTU et alias TEMP_DNS_OUT supprimés | Résolu | CAP-FWS-007 |
| ISS-008 | 2026-12-XX | Ubuntu / Fail2ban | Aucun bannissement après 4 échecs | jail.local non appliqué (maxretry 5, bantime 600 actifs) ; cause racine à confirmer | Valeurs dans jail.d/technopme.local (3 et 900 vérifiées) | Résolu, cause à confirmer | CAP-LIN-009 |
| ISS-009 | 2026-12-XX | pfSense / MGMT_ADMIN | Kali sans DNS ni Internet | Aucune règle d'autorisation correspondante | Ajout de FW-022 et FW-023 | Résolu | CAP-FWS-00X |
| ISS-010 | 2026-12-XX | pfSense / FW-018 | Destination LAN_USERS address au lieu de subnets | Paramétrage détecté à la relecture | Règle corrigée | Résolu | CAP-FWS-00X |
| ISS-011 | 2026-12-XX | Hôte / TPME-DC01 | VM en écran de récupération WinRE après arrêt brutal | Coupure de courant, pas d'onduleur | VM recréée (aucune configuration à perdre), CD/DVD déconnecté au démarrage | Résolu, risque RSK-008 | — |

## Déviations par rapport au plan

| # | Déviation | Impact | Documenté dans |
|---|---|---|---|
| 1 | Windows Server 2025 Datacenter Evaluation au lieu de Standard | Expiration à 180 jours | risk-register.md (RSK-007), asset-inventory.md |
| 2 | Fail2ban configuré via jail.d/technopme.local | Aucun | ubuntu-hardening.md |
| 3 | FW-022 et FW-023 ajoutées sur MGMT_ADMIN | Accès DNS et Web du poste d'administration | firewall-rules.md |
| 4 | Compte AKPA OWESS désactivé sur le serveur | Moindre privilège renforcé | windows-server-baseline.md |
| 5 | Snapshot Ubuntu pris avant la fin des mises à jour | Point de restauration plus ancien | ubuntu-hardening.md |
| 6 | CAP-SRV-001 non capturée | ISO déjà présente | windows-server-baseline.md |
| 7 | Remplacements DNS tpme-mon01, tpme-vuln01, tpme-fw01 différés | Adresses à confirmer en Phase 7 | firewall-rules.md |

## Points ouverts

- C5 (RDP restreint) et tests T-06, T-09 à T-12.
- Captures CAP-LIN-008 et CAP-SRV-007 à CAP-SRV-010.
- Cause racine de ISS-008.