# Couverture MITRE ATT&CK

« Télémétrie vue » : un événement est conservé en capture. Aucune des règles révisées n'est encore validée.

| Technique | Scénario | Source | Règle | Preuve |
|---|---|---|---|---|
| T1033 | whoami | Sysmon 1 | 100002 | aucune capture |
| T1003.001 | comsvcs MiniDump | Sysmon 1, 10 | 100003, 100006 | ligne de commande vue ; dump non réalisé (PID 1337 invalide) |
| T1047 / T1059.001 | PowerShell encodé via WMI | Sysmon 1 | 100004 | télémétrie vue (Wazuh) ; exécution probablement locale |
| T1136.002 | net user /add sur DC01 | Sysmon 1 | 100005 | télémétrie vue |
| T1078 / T1110 | compte leurre | Security | 100009 | événement 4625 vu (Observateur d'événements) |
| T1110 | force brute | Security 4625 | règles natives | non vérifié |
