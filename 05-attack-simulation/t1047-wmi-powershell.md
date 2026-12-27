# T1047 — WMI + PowerShell encodé

## Objectif

Détecter une exécution distante suspecte via Windows Management Instrumentation.

## Contexte

WMI est un composant natif de Windows utilisé pour l’administration locale et distante. Il peut être détourné par un attaquant pour exécuter du code sur une machine cible sans déposer d’outil externe.

Dans ce scénario, l’anomalie recherchée est la relation parent/enfant suivante :

```text
WmiPrvSE.exe → powershell.exe
```
## Simulation

Une commande est exécutée via wmic et lance un PowerShell encodé. Pour démontrer une exécution distante, elle doit partir du poste Windows 10 vers DC01 (`wmic /node:DC01 process call create …`).

Télémétrie attendue : 
```text
Source	Sysmon
Event ID	1
ParentImage	WmiPrvSE.exe
Image	powershell.exe
Indicateur	Commande encodée Base64
```
## Logique de détection
La règle recherche une relation parent/enfant suspecte :

- ParentImage contient WmiPrvSE.exe
- Image contient powershell.exe ou cmd.exe
- CommandLine contient -enc ou -encodedcommand
 
## Mapping MITRE
- T1047 — Windows Management Instrumentation
- T1059.001 — PowerShell

## Faux positifs possibles
- Scripts d’administration distante légitimes
- Outils de supervision utilisant WMI
- Maintenance système automatisée
  
## Réduction du bruit
- Exclure les comptes d’administration connus
- Corréler avec l’horaire d’exécution
- Vérifier la machine source
- Contrôler la présence d’autres événements suspects autour de l’alerte
  
## Résultat
Wazuh a collecté l'événement Sysmon sur DC01. La session observée indique une exécution probablement locale : le scénario distant reste à rejouer. Voir `06-incident-reports/IR-001-wmi-powershell.md`.
