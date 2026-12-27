# Lab AD / SOC — détection Windows

Petit lab Active Directory pour simuler des comportements offensifs, collecter la télémétrie et écrire des détections.

## Environnement
pfSense (isolation), DC01 (contrôleur de domaine), un poste Windows 10, Sysmon, Wazuh, Atomic Red Team.

## État
- Télémétrie conservée en capture pour quatre scénarios, tous sur DC01.
- Règles Wazuh révisées le 27/12/2026, **à tester**.
- Dump LSASS et exécution WMI distante à rejouer.

## Contenu
- `02-hardening/` : LAPS, compte leurre
- `04-detections/wazuh-rules/` : règles
- `05-attack-simulation/` : scénarios et résultats réels
- `06-incident-reports/IR-001-wmi-powershell.md` : analyse d'incident
- [Couverture MITRE](07-mitre-coverage/mitre-coverage-matrix.md)

## Limites
Environnement réduit. Aucune exclusion de faux positifs n'est encore définie.
