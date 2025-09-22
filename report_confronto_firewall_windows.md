# REPORT COMPLETO: CONFRONTO FIREWALL WINDOWS ON vs OFF

**Target:** VM Windows 10 
**Attaccante:** VM Kali Linux 
**Strumenti utilizzati:** Nmap 7.95

---

## 📊 CONFRONTO DIRETTO

| Configurazione | IP Target | Porte Aperte | Stato Sicurezza | OS Detection |
|---|---|---|---|---|
| **Firewall OFF** | 192.168.1.59 | 4 porte | Vulnerabile | Windows 10 |
| **Firewall ON** | 192.168.50.109 | 0 porte | **Protetto** | Non rilevabile |

---

# 🔴 PARTE 1: FIREWALL DISATTIVATO RETE DIVERSA IP:192.168.1.59 (VULNERABILE);KALI IP:10.0.2.15

## Scansione con Firewall Disattivato

### 1. OS FINGERPRINT
```
Host is up (0.0011s latency).
Not shown: 995 filtered tcp ports (no-response)
PORT     STATE SERVICE
135/tcp  open  msrpc
139/tcp  open  netbios-ssn
445/tcp  open  microsoft-ds
2869/tcp open  icslap
5357/tcp open  wsdapi
Device type: bridge|VoIP adapter|general purpose
Running (JUST GUESSING): Oracle Virtualbox (97%)
OS CPE: cpe:/o:oracle:virtualbox
Aggressive OS guesses: Oracle Virtualbox Slirp NAT bridge (97%)
```

### 2. VERSION DETECTION
```
PORT     STATE SERVICE      VERSION
135/tcp  open  msrpc        Microsoft Windows RPC
139/tcp  open  netbios-ssn  Microsoft Windows netbios-ssn
445/tcp  open  microsoft-ds Microsoft Windows 7 - 10 microsoft-ds (workgroup: WORKGROUP)
5357/tcp open  http         Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
Service Info: Host: DESKTOP-PKCDFBF; OS: Windows; CPE: cpe:/o:microsoft:windows
```

### 📋 INFORMAZIONI GENERALI (Firewall OFF)
- **IP:** 192.168.1.59
- **Hostname:** DESKTOP-PKCDFBF
- **Sistema Operativo:** Windows 10
- **Workgroup:** WORKGROUP
- **Virtualizzazione:** Oracle Virtualbox (97% confidenza)

### 🔓 PORTE APERTE (Firewall OFF)
| Porta | Servizio | Versione | Descrizione |
|-------|----------|----------|-------------|
| 135 | msrpc | Microsoft Windows RPC | Remote Procedure Call |
| 139 | netbios-ssn | Microsoft Windows netbios-ssn | NetBIOS Session Service |
| 445 | microsoft-ds | Microsoft Windows 7 - 10 | SMB File Sharing |
| 5357 | http | Microsoft HTTPAPI httpd 2.0 | Web Services Discovery |

---

# 🟢 PARTE 2: FIREWALL ATTIVO RETE UGUALE IP:192.168.50.109 (PROTETTO); KALI IP:192.168.50.100

## Scansione con Firewall Attivo

### 1. OS FINGERPRINT
```
Host is up (0.0011s latency).
All 1000 scanned ports on 192.168.50.109 are in ignored states.
Not shown: 1000 filtered tcp ports (no-response)
MAC Address: 08:00:27:D4:A4:F2 (PCS Systemtechnik/Oracle VirtualBox virtual NIC)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop
```

### 2. TUTTE LE SCANSIONI (SYN, TCP, Version Detection)
```
Host is up (0.00053s - 0.0013s latency).
All 1000 scanned ports on 192.168.50.109 are in ignored states.
Not shown: 1000 filtered tcp ports (no-response)
MAC Address: 08:00:27:D4:A4:F2 (Oracle VirtualBox virtual NIC)
```

### 📋 INFORMAZIONI GENERALI (Firewall ON)
- **IP:** 192.168.50.109
- **MAC Address:** 08:00:27:D4:A4:F2 (Oracle VirtualBox)
- **Sistema Operativo:** Non rilevabile (firewall attivo)
- **Virtualizzazione:** Oracle VirtualBox
- **Network Distance:** 1 hop

### 🔒 STATO DELLE PORTE (Firewall ON)
| Stato | Porte | Descrizione |
|-------|--------|-------------|
| **Filtrate** | 1000 | Tutte le 1000 porte TCP filtrate dal firewall |
| **Aperte** | 0 | Nessuna porta rilevata aperta |
| **Chiuse** | 0 | Nessuna porta rilevata chiusa |

---

# 📈 ANALISI COMPARATIVA

## EFFICACIA DEL FIREWALL

### 🎯 PUNTI DI FORZA (Firewall ON)
- **Blocco completo:** 100% delle scansioni bloccate
- **Nessuna esposizione:** 0 porte rilevabili
- **Risposta uniforme:** Comportamento consistente
- **OS nascosto:** Sistema operativo non identificabile

### ⚠️ VULNERABILITÀ (Firewall OFF)
- **4 servizi esposti:** MSRPC, NetBIOS, SMB, HTTPAPI
- **OS identificabile:** Windows 10 rilevato
- **Hostname visibile:** DESKTOP-PKCDFBF
- **Workgroup identificabile:** WORKGROUP


### 🔍 RILEVAZIONI OTTENUTE
**Con Firewall OFF:**
- Sistema operativo: Windows 10
- Servizi: MSRPC, NetBIOS, SMB, HTTPAPI
- Hostname e Workgroup
- 4 porte aperte su 1000

**Con Firewall ON:**
- Solo MAC address VirtualBox
- Network distance (1 hop)
- Host raggiungibile ma protetto
- 0 porte rilevabili su 1000

---

**Scansioni effettuate: OS Fingerprint, SYN Scan, TCP Connect, Version Detection**
**Configurazioni testate: Firewall ON/OFF**
