# Executive Summary: Server Zone Security (TechnoPME)

TechnoPME's server zone was designed, hardened and validated in an isolated
laboratory. It hosts a Linux server (Ubuntu) and a Windows server (Windows Server
2025), both reachable only from a dedicated administration network.

The pfSense firewall enforces a deny-by-default policy: servers can resolve DNS and
download updates, but cannot initiate connections toward user, guest or management
networks. Administrative access is limited to a single workstation, with SSH
restricted to key authentication and RDP restricted by source address. Each
administrative path is filtered twice, at the network firewall and on the host.

Security events are logged: Auditd records privileged and sensitive file activity on
Linux, Fail2ban blocks repeated authentication failures, and firewall decisions are
logged on pfSense. All 13 validation tests passed, each backed by dated evidence.

Residual risks are documented: a 180-day evaluation licence, no centralised
monitoring yet, and no power protection on the host. The next phase deploys Wazuh
to centralise monitoring, followed by vulnerability scanning, controlled penetration
testing and incident response exercises.