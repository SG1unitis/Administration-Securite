# Règles Wazuh

| ID | Détection | Source | MITRE |
|---|---|---|---|
| 100002 | whoami (information) | Sysmon 1 | T1033 |
| 100003 | rundll32 + comsvcs (nom ou ordinal) | Sysmon 1 | T1003.001 |
| 100004 / 100008 | PowerShell encodé / interpréteur lancé par WMI | Sysmon 1 | T1047, T1059.001 |
| 100005 / 100007 | Création de compte / ajout aux administrateurs | Sysmon 1 | T1136, T1098 |
| 100006 | Accès à LSASS | Sysmon 10 (ProcessAccess à activer) | T1003.001 |
| 100009 | Compte leurre | Security 4624, 4625, 4771, 4776 | T1078, T1110 |

**Ces règles révisées n'ont pas encore été chargées ni testées dans Wazuh.** Vérifier chacune avec `wazuh-logtest`, puis en rejouant le scénario.

Faux positifs attendus : administration par WMI (100008), création de comptes légitime (100005), outils de sécurité lisant LSASS (100006). Aucune exclusion n'est définie : elles dépendent de l'environnement.
