# 🏰 AD Security Lab - Complete Documentation

**[🇬🇧 English](#english) | [🇫🇷 Français](#français)**

---

## 🇬🇧 English

# AD Security Lab - Complete Documentation

Automated Active Directory lab with 500+ objects, 28 deliberate misconfigurations, and real-time log collection.

## Table of Contents
1. [Introduction](#introduction)
2. [What You Get](#what-you-get)
3. [Quick Start](#quick-start)
4. [Architecture](#architecture)
5. [28 Misconfigurations](#28-misconfigurations)
6. [AD Population](#ad-population)
7. [Real-Time Logs](#real-time-logs)
8. [Testing Tools](#testing-tools)
9. [Activity Simulator](#activity-simulator)
10. [Management Commands](#management-commands)
11. [Disclaimer](#disclaimer)

### Introduction

Deploy a fully configured Active Directory environment in minutes using Vagrant + Hyper-V. Perfect for testing AD audit tools like PingCastle, Purple Knight, BloodHound, Netwrix, and StarParrot.

### What You Get

- **DC01** : Windows Server 2022 Domain Controller (corp.lab)
- **WS01** : Windows 10 Workstation (domain-joined)
- **500+ AD Objects** : 51 users, 8 service accounts, 9 groups, 10 computers
- **28 Misconfigurations** : Across 9 vulnerability categories
- **25 Audit Subcategories** : Full logging enabled
- **Real-time Log Forwarding** : NXLog CE → Syslog
- **PowerShell Logging** : Full activity tracking

### Quick Start

**Prerequisites:**
- Windows 10/11 Pro or Server with Hyper-V
- PowerShell 5.1+ (admin)
- 15 GB free disk space
- Internet connection

**Deploy (3 steps):**

```powershell
# 1. Install Vagrant
choco install vagrant -y

# 2. Create Hyper-V network
New-VMSwitch -Name "StarParrot-Lab" -SwitchType Internal
New-NetIPAddress -IPAddress 192.168.56.1 -PrefixLength 24 `
  -InterfaceAlias "vEthernet (StarParrot-Lab)"

# 3. Deploy
git clone https://github.com/ayinedjimi/ad-security-lab.git
cd ad-security-lab
vagrant up dc01 --provider=hyperv
vagrant up ws01 --provider=hyperv
```

### Architecture

Domain Controller (DC01) on 192.168.56.10 runs AD, DNS, 500+ objects with 28 injected misconfigurations. Workstation (WS01) on 192.168.56.20 is domain-joined for activity simulation. NXLog forwards real-time Security events to Syslog (TCP 1514).

### 28 Misconfigurations

Across 9 categories: Password Policy (6), Privileged Access (5), Delegation (3), Kerberos (3), Protocol Weaknesses (3), Stale/Legacy (3), ACL/Permissions (2), GPO (1), Other (1).

Each is detectable by common AD audit tools.

### AD Population

- **6 Departments** : IT (17), Finance (10), HR (6), Marketing (6), Executives (7), Vendors (5)
- **8 Service Accounts** : SQL, Web, Exchange, SCCM, etc.
- **9 Security Groups** : With nested memberships
- **13 Organizational Units**

Default password: `P@ssw0rd!2024`

### Real-Time Logs

**Method 1: WinRM Pull**
```powershell
Invoke-Command -ComputerName DC01 -ScriptBlock {
  Get-WinEvent -LogName Security -MaxEvents 50
}
```

**Method 2: NXLog → Syslog (Recommended)**
- Auto-installed on DC01
- Receive on host: `socat TCP-LISTEN:1514,fork STDOUT`

**Method 3: Windows Event Forwarding (WEF)**
- Enterprise-grade, built-in to Windows

### Testing Tools

**PingCastle:**
```powershell
PingCastle.exe --healthcheck --server dc01.corp.lab --user CORP\svc-starparrot --password St@rP@rr0t!2024
```

**BloodHound:**
```powershell
Import-Module SharpHound.ps1
Invoke-BloodHound -CollectionMethod All -Domain corp.lab
```

**Purple Knight:**
```powershell
PurpleKnight.exe -d corp.lab -u CORP\svc-starparrot -p St@rP@rr0t!2024
```

Good tools should detect 20+ of the 28 misconfigurations.

### Activity Simulator

Generate realistic AD activity for detection testing:

```powershell
vagrant winrm dc01 -c "C:\vagrant\scripts\simulate-activity.ps1 -DurationMinutes 60 -IntervalSeconds 5"
```

Generates: logons, lockouts, group changes, password resets, Kerberoasting attempts, PowerShell activity, privilege escalation, LDAP queries.

### Management Commands

```powershell
vagrant up          # Start all VMs
vagrant halt        # Stop all
vagrant destroy -f  # Delete all
vagrant snapshot save dc01 "clean-state"   # Save checkpoint
vagrant snapshot restore dc01 "clean-state" # Restore
vagrant winrm dc01  # SSH/WinRM into DC01
```

### Disclaimer

For authorized security testing and education only. Misconfigurations are intentional and sandboxed. Never deploy in production.

---

## 🇫🇷 Français

# AD Security Lab - Documentation Complète

Lab Active Directory automatisé avec 500+ objets, 28 mauvaises configurations intentionnelles et collecte de logs temps réel.

## Table des matières
1. [Introduction](#introduction-1)
2. [Qu'est-ce que tu reçois](#quest-ce-que-tu-reçois)
3. [Démarrage rapide](#démarrage-rapide)
4. [Architecture](#architecture-1)
5. [28 Mauvaises configurations](#28-mauvaises-configurations)
6. [Population AD](#population-ad)
7. [Logs temps réel](#logs-temps-réel)
8. [Tester des outils](#tester-des-outils)
9. [Simulateur d'activité](#simulateur-dactivité)
10. [Commandes de gestion](#commandes-de-gestion)
11. [Disclaimer](#disclaimer-1)

### Introduction

Déployer un environnement Active Directory complet en quelques minutes avec Vagrant + Hyper-V. Parfait pour tester les outils d'audit AD comme PingCastle, Purple Knight, BloodHound, Netwrix et StarParrot.

### Qu'est-ce que tu reçois

- **DC01** : Windows Server 2022 Domain Controller (corp.lab)
- **WS01** : Windows 10 Workstation (domain-joined)
- **500+ Objets AD** : 51 utilisateurs, 8 comptes service, 9 groupes, 10 ordinateurs
- **28 Mauvaises configurations** : Across 9 catégories de vulnérabilités
- **25 Sous-catégories d'audit** : Audit complet activé
- **Transfert de logs temps réel** : NXLog CE → Syslog
- **Enregistrement PowerShell** : Suivi complet d'activité

### Démarrage rapide

**Prérequis:**
- Windows 10/11 Pro ou Server avec Hyper-V
- PowerShell 5.1+ (admin)
- 15 GB espace disque libre
- Connexion Internet

**Déployer (3 étapes):**

```powershell
# 1. Installer Vagrant
choco install vagrant -y

# 2. Créer réseau Hyper-V
New-VMSwitch -Name "StarParrot-Lab" -SwitchType Internal
New-NetIPAddress -IPAddress 192.168.56.1 -PrefixLength 24 `
  -InterfaceAlias "vEthernet (StarParrot-Lab)"

# 3. Déployer
git clone https://github.com/ayinedjimi/ad-security-lab.git
cd ad-security-lab
vagrant up dc01 --provider=hyperv
vagrant up ws01 --provider=hyperv
```

### Architecture

Domain Controller (DC01) sur 192.168.56.10 exécute AD, DNS, 500+ objets avec 28 mauvaises configurations injectées. Workstation (WS01) sur 192.168.56.20 est domain-joined pour simulation d'activité. NXLog transfère les événements Security temps réel à Syslog (TCP 1514).

### 28 Mauvaises configurations

Across 9 catégories: Politique mot de passe (6), Accès privilégié (5), Délégation (3), Kerberos (3), Faiblesses protocole (3), Stale/Héritage (3), ACL/Permissions (2), GPO (1), Autre (1).

Chacun détectable par les outils d'audit AD communs.

### Population AD

- **6 Départements** : IT (17), Finance (10), HR (6), Marketing (6), Executives (7), Vendors (5)
- **8 Comptes service** : SQL, Web, Exchange, SCCM, etc.
- **9 Groupes de sécurité** : Avec memberships imbriqués
- **13 Unités organisationnelles**

Mot de passe par défaut: `P@ssw0rd!2024`

### Logs temps réel

**Méthode 1: WinRM Pull**
```powershell
Invoke-Command -ComputerName DC01 -ScriptBlock {
  Get-WinEvent -LogName Security -MaxEvents 50
}
```

**Méthode 2: NXLog → Syslog (Recommandé)**
- Auto-installé sur DC01
- Réception sur host: `socat TCP-LISTEN:1514,fork STDOUT`

**Méthode 3: Windows Event Forwarding (WEF)**
- Niveau entreprise, intégré à Windows

### Tester des outils

**PingCastle:**
```powershell
PingCastle.exe --healthcheck --server dc01.corp.lab --user CORP\svc-starparrot --password St@rP@rr0t!2024
```

**BloodHound:**
```powershell
Import-Module SharpHound.ps1
Invoke-BloodHound -CollectionMethod All -Domain corp.lab
```

**Purple Knight:**
```powershell
PurpleKnight.exe -d corp.lab -u CORP\svc-starparrot -p St@rP@rr0t!2024
```

Les bons outils devraient détecter 20+ des 28 mauvaises configurations.

### Simulateur d'activité

Générer activité AD réaliste pour tester détection:

```powershell
vagrant winrm dc01 -c "C:\vagrant\scripts\simulate-activity.ps1 -DurationMinutes 60 -IntervalSeconds 5"
```

Génère: logons, lockouts, changements groupes, resets password, tentatives Kerberoasting, activité PowerShell, escalade privilèges, requêtes LDAP.

### Commandes de gestion

```powershell
vagrant up          # Démarrer tous les VMs
vagrant halt        # Arrêter tous
vagrant destroy -f  # Supprimer tous
vagrant snapshot save dc01 "clean-state"   # Sauvegarder checkpoint
vagrant snapshot restore dc01 "clean-state" # Restaurer
vagrant winrm dc01  # SSH/WinRM dans DC01
```

### Disclaimer

Pour tests de sécurité autorisés et éducation uniquement. Les mauvaises configurations sont intentionnelles et sandboxées. Ne jamais déployer en production.