# Dell PowerProtect DD i Commvault - Dokumentacja Integracji

Pełna dokumentacja techniczna integracji systemu Commvault z urządzeniami Dell PowerProtect Data Domain (DD). Ten dokument zawiera szczegółowe instrukcje konfiguracji, best practices i rozwiązywanie problemów dla środowisk produkcyjnych.

## Spis treści

- [Komponenty rozwiązania](#komponenty-rozwiązania)
- [Architektura referencyjna](#architektura-referencyjna)
- [Wymagania wstępne](#wymagania-wstępne)
- [Konfiguracja DD Boost Storage Library](#konfiguracja-dd-boost-storage-library)
- [Interface Groups (ifgroup) i failover](#interface-groups-ifgroup-i-failover)
- [Konfiguracja CIFS](#konfiguracja-cifs)
- [Konfiguracja NFS](#konfiguracja-nfs)
- [Konfiguracja DD BoostFS](#konfiguracja-dd-boostfs)
- [Konfiguracja DD VTL](#konfiguracja-dd-vtl)
- [Wykonywanie backupów](#wykonywanie-backupów)
- [Przywracanie danych (Restore)](#przywracanie-danych-restore)
- [Best Practices - DDBoost Access (11.30.x)](#best-practices---ddboost-access-1130x)
- [Best Practices - DDBoost Client (11.32.x)](#best-practices---ddboost-client-1132x)
- [Tabela kompatybilności funkcji](#tabela-kompatybilności-funkcji)
- [Replikacja DD](#replikacja-dd)
- [Dell Cloud Tier](#dell-cloud-tier)
- [WORM / Retention Lock](#worm--retention-lock)
- [Konwersja biblioteki](#konwersja-biblioteki)
- [Tuning Commvault](#tuning-commvault)
- [Rozwiązywanie problemów i wskazówki](#rozwiązywanie-problemów-i-wskazówki)
- [Źródła i dokumentacja](#źródła-i-dokumentacja)

---

## Komponenty rozwiązania

### Dell PowerProtect DD (Data Domain)

Urządzenie dedykowane do backupu z zaawansowanymi funkcjami deduplikacji i ochrony danych:

- **DD Series Appliances**: Linia nowoczesnych urządzeń o zróżnicowanych parametrach wydajności
- **DDOS (DataDomain Operating System)**: System operacyjny z zaawansowanymi funkcjami
- **Deduplicatio 65:1**: Wysoki wskaźnik kompresji i deduplikacji danych
- **Data Invulnerability Architecture**: Architektura zabezpieczająca integralność danych
- **DD Boost**: Protokół optymalizacji transferu danych z deduplikacją po stronie klienta
- **Cloud Tier**: Funkcja warstwowania danych do chmury publicznej
- **DD Replicator**: Narzędzie do replikacji danych między urządzeniami DD
- **High Availability (HA)**: Wysokiej dostępności dla ciągłości operacyjnej
- **Virtual Tape Library (VTL)**: Emulacja taśmowej biblioteki magnetycznej

### Commvault

Platforma do zarządzania i odzyskiwaniem danych:

- **CommServe**: Serwer centralny zarządzający całym systemem
- **MediaAgent**: Agent do transferu danych między klientami a magazynem
- **iDataAgent**: Agent do backup'u danych z różnych źródeł
- **Client**: Urządzenie będące źródłem lub przeznaczeniem danych
- **Storage Policy**: Polityka definiująca sposób przechowywania danych
- **Subclient**: Jednostka logiczna zawierająca dane do backup'u
- **CommCell Console**: Interfejs graficzny do zarządzania systemem

---

## Architektura referencyjna

Integacja Commvault z Dell PowerProtect DD obsługuje wiele ścieżek dostępu do danych:

```
┌─────────────────────────────────────────────────────────────┐
│                        Commvault                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────────────┐  │
│  │ CommServe│  │MediaAgent│  │      iDataAgent         │  │
│  └──────────┘  └──────────┘  └──────────────────────────┘  │
└────────┬──────────────────┬──────────────────────────────────┘
         │                  │
    ┌────┴────┬─────────────┼─────────┬──────────┐
    │          │             │         │          │
  CIFS        NFS        DD Boost     VTL       BoostFS
    │          │             │         │          │
    └────┬─────┴─────────────┼─────────┴──────────┘
         │                   │
    ┌────▼──────────────────▼────────────────┐
    │  Dell PowerProtect Data Domain (DD)    │
    │  ┌────────────────────────────────┐   │
    │  │   DD Storage / Deduplication   │   │
    │  │   Cloud Tier / Replication     │   │
    │  │   VTL / BoostFS                │   │
    │  └────────────────────────────────┘   │
    └────────────────────────────────────────┘
```

Urządzenie DD dostępne jako:
- **CIFS Share**: Plik do bezpośredniego montowania w Windows
- **NFS Export**: Plik do montowania w Linux
- **DD Boost Target**: Optymalizowana ścieżka deduplikacji
- **Virtual Tape Library**: Taśmowa biblioteka wirtualna
- **BoostFS**: System plików oparty na FUSE z deduplikacją

---

## Wymagania wstępne

### Wersje oprogramowania

| Komponent | Minimalna wersja | Uwagi |
|-----------|-----------------|-------|
| Dell PowerProtect DD OS | 6.1+ | Zalecane 7.8+ |
| Commvault CommCell | Bieżąca | Z MediaAgent |
| DD Boost Access | CV 11.30.44+ | DDOS 7.8+ |
| DD Boost Client | CV 11.32.35+ | DDOS 7.8+ |

### Licencje obowiązkowe

- **Commvault**: Licencja podstawowa dla CommCell
- **MediaAgent**: Licencja dla każdego MediaAgent
- **DD Boost**: Licencja DD Boost dla każdego urządzenia DD
- **DD Replicator**: Licencja replikacji (jeśli wymagana)
- **Virtual Tape Library**: Licencja VTL (jeśli używana)
- **Cloud Tier**: Licencja Cloud Tier (jeśli wymagana)

### Sprzęt i oprogramowanie

- **SQL Server**: Na serwerze CommServe
- **Windows Domain Controller**: Do uwierzytelniania
- **Backup Agents**: Na każdym kliencie
- **BoostFS Plugin**: Na MediaAgent (dla DD BoostFS)
- **Protokoły**: CIFS/SMB lub NFS dla dostępu sieciowego

---

## Konfiguracja DD Boost Storage Library

DD Boost obsługuje dwa modele architektoniczne:

### 1. Media Direct (DD Boost Access)

**Wymagania**: CV 11.30.44+, DDOS 7.8+

W modelu Media Direct deduplikacja odbywa się na urządzeniu DD po stronie serwera.

#### Krok 1: Włączenie DD Boost na CommServe

Ustawienie globalne `ActivateDDBoost`:

```
Name: ActivateDDBoost
Category: CommServDB.GxGlobalParam
Type: Boolean
Value: True
```

Ustawić w CommCell Console:
1. Przejść do **Control Panel > Server > Configure > Global Configuration**
2. Dodać/zmodyfikować parametr `ActivateDDBoost` na `True`
3. Zrestartować serwisy

#### Krok 2: Zdefiniować Storage Library DD Boost Access

W CommCell Console:

1. **Protect > Manage > Storage > Storage Libraries**
2. Kliknąć **New Library**
3. **Library Type**: DD Boost Storage Library
4. **Access Type**: Media Direct
5. **DD Device Name**: IP lub FQDN urządzenia DD
6. **Credentials**: Użytkownik DD z uprawnieniami DD Boost
7. **Storage Unit**: Wybrać lub utworzyć

#### Krok 3: Konfiguracja Storage Policy

1. **Protect > Manage > Policies > Storage Policies**
2. Nowa polityka lub edycja istniejącej
3. **Primary Copy**: Ustawić DD Boost Storage Library
4. **Number of Data Readers**: Domyślnie 2-4
5. **Data Transfer Options**: Compression OFF (DD robi deduplikację)

### 2. Client Direct (DD Boost Client)

**Wymagania**: CV 11.32.35+, DDOS 7.8+

W modelu Client Direct deduplikacja odbywa się na stronie klienta.

#### Krok 1: Instalacja DD Boost Client

Na każdym MediaAgent instalujący DD Boost Client:

```bash
# Windows
msiexec /i DDBoostClientSetup-x64.msi /quiet

# Linux
rpm -ivh ddboostclient-*.x86_64.rpm
```

#### Krok 2: Konfiguracja DD Boost Client

Uruchomić DD Boost Client Configuration:

```powershell
# Windows - Linia komend
"C:\Program Files\EMC\DDBoostClient\bin\ddboostclient.exe" config --enable
```

#### Krok 3: Zdefiniować Storage Library DD Boost Client

W CommCell Console:

1. **Protect > Manage > Storage > Storage Libraries**
2. **New Library**
3. **Library Type**: DD Boost Storage Library
4. **Access Type**: Client Direct
5. **DD Devices**: Dodać IP/FQDN urządzeń DD
6. **Credentials**: Użytkownik DD
7. **BoostFS Mount Point** (jeśli używane): /mnt/boost
8. **Disable Client Side Dedup**: FALSE (umożliwia dedup na DD)

#### Krok 4: Włączenie ActivateDDBoost

Identyczne jak w Media Direct:

```
Name: ActivateDDBoost
Category: CommServDB.GxGlobalParam
Type: Boolean
Value: True
```

---

## Interface Groups (ifgroup) i failover

**SEKCJA KRYTYCZNA** - Poprawna konfiguracja ifgroup jest kluczowa dla niezawodności.

### Co robi Interface Group

Interface Group (ifgroup) to logiczna grupowanie interfejsów sieciowych na urządzeniu DD:

- **Load Balancing**: Dystrybucja ruchu między wiele interfejsów
- **Failover**: Automatyczne przełączenie na interfejs zapasowy w przypadku awarii
- **Transparencja**: Dla klienta jeden adres IP, wiele fizycznych połączeń
- **Wydajność**: Możliwość agregacji przepustowości

### Ograniczenia i specyfikacja

- **Maksymalnie 32 interfejsy** na jedną grupę
- **Unikatowe interfejsy fizyczne**: Każdy interfejs musi być na innym porcie fizycznym
- Nie można łączyć interfejsów z różnych kart sieciowych

### Precedencja wyboru interfejsu przez klienta

Klient (MediaAgent) wybiera interfejs w następującej kolejności:

```
1. IP Address  - Dokładne dopasowanie adresu IP
2. IP Range    - Dopasowanie do zakresu IP
3. Client Name - Dopasowanie nazwy klienta
4. Domain Name - Dopasowanie domeny Kerberos
5. All Clients - Fallback (*) - wszystkie klienty
```

### Wymuszenie Interface Group

Aby wymusić użycie ifgroup przez wszystkich klientów:

```bash
# Na urządzeniu DD
system> set ENFORCE_IFGROUP_RW=TRUE
system> filesys restart
```

To wymusza Data Path przez ifgroup. **Ścieżka kontroli (CONTROL PATH) nadal wymaga osobnej konfiguracji.**

### Ścieżka danych vs Ścieżka kontroli

**Data Path (ŚCIEŻKA DANYCH)**:
- Obsługiwana przez ifgroup
- Automatyczny failover
- DD Boost, CIFS, NFS transfery

**Control Path (ŚCIEŻKA KONTROLI)**:
- Bez automatycznego failover w ifgroup
- Wymaga osobnej konfiguracji
- **ZALECENIE**: Używać DNS Round-Robin

### Rekomendacja praktyczna

1. **Skonfigurować ifgroup dla DATA PATH**:

```bash
# DD System Manager > Protocols > DD Boost > IP Network
# Lub CLI:
system> dd-boost ifgroup add all_clients 192.168.1.10 192.168.1.11 192.168.1.12
```

2. **Skonfigurować DNS Round-Robin dla CONTROL PATH**:

```dns
; DNS Records
dd-hostname.example.com.  IN  A  192.168.1.10
dd-hostname.example.com.  IN  A  192.168.1.11
dd-hostname.example.com.  IN  A  192.168.1.12
```

3. **W Commvault Storage Library**: Używać `dd-hostname.example.com` jako adres DD

### Komendy CLI ifgroup

```bash
# Wyświetlić istniejące ifgroups
system> dd-boost ifgroup list

# Dodać nową grupę interfejsów
system> dd-boost ifgroup add <name> <ip1> <ip2> ... <ipN>

# Usunąć ifgroup
system> dd-boost ifgroup remove <name>

# Wyświetlić szczegóły
system> dd-boost ifgroup show <name>

# Test failover
system> dd-boost ifgroup test <name>
```

### Interface Groups dla MFR (Multi-Tier Replication)

MFR (Multi-Tier File Replication) ma osobne konfiguracje ifgroup dla:
- DD Replication interfejsów
- DD Boost interfejsów

Konfigurować je niezależnie:

```bash
# Regular ifgroup
system> dd-boost ifgroup add cv_clients 192.168.1.10 192.168.1.11

# MFR Replication ifgroup
system> replication ifgroup add mfr_replica 192.168.1.20 192.168.1.21
```

---

## Konfiguracja CIFS

CIFS (Common Internet File System) umożliwia dostęp do DD jak zwykły udział sieciowy Windows.

### Krok 1: Włączenie CIFS na DD

W DD System Manager:

1. **System > Protocols > CIFS**
2. **Enable CIFS**: ON
3. **Workgroup/Domain**: Konfiguracja uwierzytelniania
4. Zapisać

Lub CLI:

```bash
system> cifs enable
system> cifs config set workgroup EXAMPLE_DOMAIN
```

### Krok 2: Tworzenie CIFS Share

W DD System Manager:

1. **Protocols > CIFS > Shares**
2. **New Share**
3. **Share Name**: backup_cifs
4. **MTree**: /datadomain/mtree1
5. **Permission**: Collaborative
6. Ustawić użytkownika DD z uprawnieniami

Lub CLI:

```bash
system> cifs share add backup_cifs /datadomain/mtree1 --mode=collaborative
system> cifs share modify backup_cifs --permission=read-write
```

### Krok 3: Weryfikacja CIFS

```bash
# Sprawdzić status
system> cifs status

# Wyświetlić dostępne udziały
system> cifs share show

# Modyfikować udzział
system> cifs share modify <share-name> --option value
```

### Krok 4: Dodanie CIFS Device w Commvault

W CommCell Console:

1. **Protect > Manage > Storage > Storage Libraries**
2. **New Library**
3. **Library Type**: Disk Library
4. **Mount Path**: \\\\DD-HOSTNAME\\backup_cifs
5. **Network Connection**: Użytkownik DD (svc_backup)
6. **Credentials**: Hasło

Lub Expert Storage Configuration (ESC):

```
Library Type: Disk Library
Mount Type: NAS
NAS Server: DD-HOSTNAME
NAS Mount: \\backup_cifs
Protocol: CIFS/SMB
```

---

## Konfiguracja NFS

NFS (Network File System) umożliwia dostęp do DD z systemów Linux/Unix.

### Krok 1: Włączenie NFS na DD

W DD System Manager:

1. **System > Protocols > NFS**
2. **Enable NFS**: ON
3. **NFS Version**: v3 (zalecane) lub v4
4. Zapisać

CLI:

```bash
system> nfs enable
system> nfs config set version v3
```

### Krok 2: Tworzenie NFS Export

W DD System Manager:

1. **Protocols > NFS > Exports**
2. **New Export**
3. **Export Path**: /datadomain/mtree1
4. **Client Access**: Wybrać MediaAgent IP
5. **Permissions**: read-write

CLI:

```bash
system> nfs add /datadomain/mtree1 --client=192.168.1.100 --access=read-write
system> nfs add /datadomain/mtree1 --client=192.168.1.* --access=read-write
```

### Krok 3: Weryfikacja NFS

```bash
# Status NFS
system> nfs status

# Wyświetlić klientów
system> nfs show clients

# Wyświetlić exporty
system> nfs show
```

### Krok 4: Montowanie na MediaAgent (Linux)

Na MediaAgent Linux:

```bash
# Zainstalować nfs-utils
sudo yum install nfs-utils
# lub
sudo apt-get install nfs-common

# Montowanie
sudo mkdir -p /mnt/dd_backup
sudo mount -t nfs -o hard,intr DD-HOSTNAME:/datadomain/mtree1 /mnt/dd_backup

# Sprawdzić montowanie
df -h /mnt/dd_backup
```

### Krok 5: Dodanie NFS Device w Commvault

W CommCell Console:

1. **Protect > Manage > Storage > Storage Libraries**
2. **New Library**
3. **Library Type**: Disk Library
4. **Mount Path**: /mnt/dd_backup (lokalna ścieżka)
5. **Network Connection**: NFS
6. **NFS Server**: DD-HOSTNAME
7. **NFS Mount**: /datadomain/mtree1

---

## Konfiguracja DD BoostFS

BoostFS to system plików oparty na FUSE z wbudowaną deduplikacją DD.

### Wymagania

- DDOS 6.0+
- DD Boost Client na MediaAgent
- Kernelowy FUSE support

### Krok 1: Przygotowanie DD

Weryfikacja na urządzeniu DD:

```bash
# Sprawdzić status filesys
system> filesys status

# Sprawdzić DD Boost
system> ddboost status

# Włączyć DD Boost (jeśli wyłączone)
system> ddboost enable

# Włączyć distributed segment processing (zalecane)
system> ddboost option set segment-processing=enabled
```

### Krok 2: Tworzenie użytkownika DD Boost

```bash
# Tworzy użytkownika z DD Boost uprawnieniami
system> user add boostfs-user
system> user grant boostfs-user boostfs

# Ustawić hasło
system> user password boostfs-user
```

### Krok 3: Tworzenie Storage Unit (MTree)

```bash
# Tworzy unit dla BoostFS
system> mtree create /datadomain/boost_unit
system> mtree access add /datadomain/boost_unit boostfs-user backup
```

### Krok 4: Instalacja DD Boost Client - Windows

1. Pobrać MSI: `DDBoostClientSetup-x64.msi`
2. Zainstalować:

```powershell
msiexec /i DDBoostClientSetup-x64.msi /quiet INSTALLPATH="C:\Program Files\EMC\DDBoostClient"
```

3. Konfiguracja lockbox:

```powershell
"C:\Program Files\EMC\DDBoostClient\bin\ddboostclient.exe" lockbox --user=boostfs-user --password=PASSWORD --host=DD-HOSTNAME
```

4. Montowanie BoostFS:

```powershell
"C:\Program Files\EMC\DDBoostClient\bin\boostfs.exe" mount --mountpoint=X: --user=boostfs-user --host=DD-HOSTNAME --storageunit=/datadomain/boost_unit
```

### Krok 5: Instalacja DD Boost Client - Linux

1. Zainstalować RPM:

```bash
sudo rpm -ivh ddboostclient-*.x86_64.rpm
```

2. Konfiguracja lockbox:

```bash
sudo /opt/EMC/boostfs/bin/ddboostclient lockbox --user=boostfs-user --password=PASSWORD --host=DD-HOSTNAME
```

3. Montowanie BoostFS:

```bash
sudo mkdir -p /mnt/boostfs
sudo /opt/EMC/boostfs/bin/boostfs mount --mountpoint=/mnt/boostfs --user=boostfs-user --host=DD-HOSTNAME --storageunit=/datadomain/boost_unit
```

4. Trwałe montowanie (fstab):

```
boostfs#boostfs-user@DD-HOSTNAME:/datadomain/boost_unit /mnt/boostfs boostfs defaults,auto 0 0
```

### Krok 6: Dodanie do Commvault

W CommCell Console:

1. **Protect > Manage > Storage > Storage Libraries**
2. **New Library**
3. **Library Type**: DD Boost Storage Library
4. **Access Type**: BoostFS Direct
5. **BoostFS Mount Path**: X: (Windows) lub /mnt/boostfs (Linux)
6. **DD Server**: DD-HOSTNAME
7. **User**: boostfs-user
8. Zapisać

---

## Konfiguracja DD VTL

Virtual Tape Library emuluje tradycyjną bibliotekę taśmową.

### Wymagania

- Fibre Channel connectivity
- VTL license na DD
- HBA (Host Bus Adapter) na MediaAgent

### Krok 1: Konfiguracja Fiber Channel na DD

W DD System Manager:

1. **System > Protocols > Fibre Channel**
2. **Enable FC**: ON
3. **LUN Mapping**: Mapowanie do VTL
4. Zapisać

CLI:

```bash
system> fc enable
system> fc show
system> fc lun show
```

### Krok 2: Tworzenie VTL Group

```bash
# Tworzy grupę VTL
system> vtl group create vtl_group_1

# Dodaj media
system> vtl media create vtl_group_1 10  # 10 cartridges

# Zweryfikuj
system> vtl show
system> vtl media show
```

### Krok 3: Weryfikacja Fiber Channel

Na MediaAgent Linux z dostępem FC:

```bash
# Sprawdzić dostęp HBA
lspci | grep -i "Fibre Channel"

# Wyświetlić dostępne LUN
lsscsi -H

# Wyświetlić dyski
lsblk
```

### Krok 4: Dodanie VTL Library w Commvault

W CommCell Console:

1. **Protect > Manage > Storage > Libraries and Drives**
2. **Detect Devices**
3. Znaleźć urządzenie DD VTL
4. **Configure Device**
5. **Library Type**: Tape Library
6. **Drive Count**: Liczba napędów
7. **Slots**: Liczba slotów
8. Zapisać

Lub automatycznie:

```
CommCell Console > Protect > Manage > Storage > Configure Devices
```

---

## Wykonywanie backupów

### Wymagania wstępne

- Storage Policy skonfigurowana z DD (CIFS/NFS/BoostFS/VTL)
- iDataAgent zainstalowany na kliencie
- MediaAgent skonfigurowany
- Connectivity verificato

### Krok 1: Tworzenie Subclient

W CommCell Console:

1. **Protect > Data Protection > Clients > [CLIENT_NAME]**
2. **+ New Sub-client** (jeśli wymagana)
3. **General Tab**:
   - Name: backup_files
   - Data Source: Wybrać źródło (np. C:\Data)

4. **Content Tab**: Dodać ścieżki do backup'u

5. **Storage Device Tab**:
   - **Backup Device**: DD Storage Library (DD Boost/CIFS/NFS)
   - **Policy**: Storage Policy z DD
   - Zapisać

### Krok 2: Data Transfer Options

W Storage Policy:

1. **Protect > Manage > Policies > Storage Policies > [POLICY_NAME]**
2. **Primary Copy > Data Transfer Options**:
   - **Compression**: OFF (DD robi kompresję/dedup)
   - **Deduplication**: Disabled (jeśli DD Boost Access)
   - **Encryption**: Only DD encryption (nie CV encryption)
3. Zapisać

### Krok 3: Wykonanie Backup

W CommCell Console:

1. **Protect > Data Protection > Backup > [CLIENT_NAME]**
2. Wybrać Subclient
3. **Backup Type**: Full
4. **Run Backup**
5. Zatwierdzić

### Krok 4: Monitorowanie Backup

**Job Controller**:

```
CommCell Console > Monitor > Job Controller
```

Wyświetla:
- Status backu (Running, Completed, Failed)
- Prędkość transferu (MB/s)
- Dane przesłane
- Deduplikacja ratio
- Czas pozostały

---

## Przywracanie danych (Restore)

### Browse and Restore

W CommCell Console:

1. **Restore > Browse and Restore**
2. Wybrać Client i Backupset
3. **Browse Data**:
   - Wybrać dane do restore
   - Katalog, pliki, lub cały folder
4. **Restore**

### Browse Options

1. **Latest**: Ostatnia wersja danych
2. **Point in Time**: Wybór daty/czasu
3. **Time Range**: Zakres czasowy

### Restore Options

1. **Destination**:
   - **Original Location**: Przywrócić na oryginalną ścieżkę
   - **Alternate Location**: Wybrać inną ścieżkę

2. **Overwrite**:
   - Overwrite existing files: ON/OFF
   - Create new version: ON/OFF

3. **Restore Paths**:
   - Mapowanie ścieżek źródłowych na docelowe

4. **Restores from DD Boost**:
   - Automatycznie wymaga DD Boost uprawniencies
   - Szyfrowanie: Używa DD encryption

5. **Recovery Path**:
   - **Recover through**: Wybór MediaAgent
   - Najlepiej ten sam, który robił backup

---

## Best Practices - DDBoost Access (11.30.x)

DDBoost Access (Media Direct) to modół deduplikacji po stronie serwera.

### Deduplikacja

1. **CV Dedup + DD Dedup**: Używać razem dla maksymalnej deduplikacji
2. **Format**: Utrzymać ten sam format danych dla obu systemów
3. **Dedup Database**: Przechowywać na szybkim storage (SSD)
4. **Settings**:
   - Enable CV dedup: YES
   - CV Dedup age policy: 90 dni
   - DD Dedup: Automatic

### Compression

- **CV Compression**: ON (dd robi own compression)
- **Transfer Compression**: OFF
- **Storage Compression**: Obsługiwana przez DD

### Encryption

1. **CV Encryption**: OFF
2. **DD On-Wire Encryption**: ON (encryption w tranzycie)
3. **DD Encryption At Rest**: ON (szyfrowanie na dysku)

**WAŻNE**: Używać tylko DD encryption, nie CV encryption dla Media Direct.

### Authentication

- **Mode**: Anonymous (zalecane dla performance)
- **Alternative**: Named User z uprawnieniami DD Boost

### Replication

- **DD Mtree Replication**: Obsługiwana
- **MFR (Multi-Tier)**: Obsługiwana na Cloud Tier
- **Retention Lock**: Obsługiwana z WORM

### Dedup Database

Settings w CommCell:

```
CommCell Console > Control Panel > Server > Configure > Global Configuration

Parameter: DeduplicationDataSourceFilePattern
Value: Do not Deduplicate against objects older than 90 days
```

---

## Best Practices - DDBoost Client (11.32.x)

DDBoost Client (Client Direct) to deduplikacja po stronie klienta.

### Deduplikacja

1. **DD Client-Side Dedup**: ENABLED (to jest główna zaleta Client Direct)
2. **CV Dedup**: Disabled (DD robi dedup)
3. **Dedup Performance**: Wyższa niż Media Direct (local processing)
4. **Retention Lock Integration**: Obsługiwana dla archiwizacji

### Compression

- **CV Compression**: DISABLED (DD robi kompresję)
- **DD Compression**: Automatic
- **Exception**: Włączyć CV compression dla:
  - Data Movement do Cloud Tier z CV secondary copy
  - Non-Client Direct transfers

### Encryption

1. **DD In-Flight Encryption**: ON
2. **DD Encryption At Rest**: ON
3. **CV Encryption**: OFF
4. **Authentication**: Anonymous (wydajność)

### Cloud Tiering

- **DD Native Cloud Tiering**: Obsługiwana
- **Cloud Tier Compression**: DD (nie CV)
- **Data Movement**: DD robi automatic lifecycle

### Optimizations

- **DD Optimized Replication**: Włączone dla MFR
- **DD Virtual Synthetics**: Obsługiwana
- **DD Automatic Multi Streaming**: Włączone
- **DD SmartScale**: Automatyczne scaling

### Vault (Archive)

- **CRS Vault**: Cloud Retention Storage vault
- **Lifecycle**: Automatic archiwizacja do Cloud Tier

---

## Tabela kompatybilności funkcji

| Funkcja | DDBoost Access (11.30) | DDBoost Client (11.32) | Uwagi |
|---------|------------------------|------------------------|--------|
| DD Client-Side Dedup | ✗ | ✓ | Client Direct tylko |
| CV Dedup Database | ✓ | ✗ | Media Direct tylko |
| DD Boost Compressed Restore | ✓ | ✓ | Automatyczne |
| DD Boost over Fibre Channel | ✗ | ✓ | Wyższa wydajność |
| DD Mtree Replication | ✓ | ✓ | Obsługiwana w obu |
| DD Multi-Tier Replication (MFR) | ✓ | ✓ | Z Cloud Tier |
| DD In-Flight Encryption | ✓ | ✓ | AES-256 |
| DD Encryption At Rest | ✓ | ✓ | On device |
| DD Retention Lock | ✓ | ✓ | WORM compliance |
| DD Automatic Retention Lock | ✗ | ✗ | Manual lock only |
| Secure Linux (SELinux) | ✓ | ✓ | Obsługiwana |
| DD Interface Groups | ✓ | ✓ | Load balancing |
| DD Automatic Multi-Streaming | ✓ | ✓ | Parallel transfers |
| DD Optimized Replication | ✓ | ✓ | Bandwidth efficient |
| DD Virtual Synthetics | ✓ | ✓ | Synthetic full backup |
| DD Oracle App Optimization | ✓ | ✓ | App-aware backup |
| DD Statistics in CV | ✓ | ✓ | Reporting |
| Cloud Retention Storage (CRS) | ✓ | ✓ | Archive to cloud |
| DD Native Cloud Tiering | ✓ | ✓ | Active Tier to cloud |
| DD IA / IR (Immediate Access) | ✓ | ✓ | Cloud retrieval |
| DD SmartScale | ✓ | ✓ | Auto scaling |
| DD VE in Public Cloud | ✓ | ✓ | Virtual Edition |

---

## Replikacja DD

DD Replicator zapewnia asynchroniczną replikację między urządzeniami DD.

### Przegląd replikacji

- **Automatic Replication**: Replikacja w tle
- **Manual Replication**: Na żądanie
- **Restore from Replica**: Odzyskiwanie z repliki
- **MTree Replication**: Unit-level replication
- **Bandwidth Management**: Kontrola ruchu

### Krok 1: Włączenie DD Replicator

Na urządzeniu DD (Primary):

```bash
system> replication enable
system> replication config set license-key=XXXXX
```

Na urządzeniu DD (Secondary):

```bash
system> replication enable
system> replication license set XXXXX
```

### Krok 2: Tworzenie Replication Pair

W DD System Manager (Primary):

1. **System > Replication > Automatic**
2. **New Pair**
3. **MTree**: /datadomain/mtree1
4. **Remote DD**: IP secondary urządzenia
5. **Credentials**: Admin user secondary
6. **Schedule**: Wg potrzeb (hourly, daily, etc.)
7. Zapisać

Lub CLI:

```bash
system> replication pair create /datadomain/mtree1 192.168.2.10 ADMIN_USER ADMIN_PASS --schedule=hourly
```

### Krok 3: Monitorowanie replikacji

```bash
# Status replikacji
system> replication status

# Historia replikacji
system> replication history

# Szczegóły MTree
system> mtree show /datadomain/mtree1
```

### Krok 4: Restore z replikacji

Na Secondary urządzeniu:

**Via CIFS**:
```bash
# CIFS share punktuje do repliki
system> cifs share add backup_replica /datadomain/mtree1_replica
```

**Via NFS**:
```bash
# NFS export z repliki
system> nfs add /datadomain/mtree1_replica --client=192.168.3.* --access=read-only
```

**Via BoostFS**:
```bash
# BoostFS z repliki (read-only)
system> mtree access add /datadomain/mtree1_replica boostfs-user read
```

### Ważne uwagi

1. **Read-Only**: Replica jest read-only dom{�lnie
2. **DD Boost User**: UID/GID muszą być zsynchronizowane między Primary i Secondary
3. **Bandwidth**: Replikacja może konsumować dużo bandwidth
4. **RPO**: Recovery Point Objective = interwał replikacji
5. **RTO**: Recovery Time Objective = czas failover

---

## Dell Cloud Tier

Cloud Tier to narzędzie do warstwowania danych do chmury publicznej.

### Przegląd

- **DDOS 6.0+**: Wymagana
- **Active Tier**: Warstwowanie na chmurę
- **Automatic Lifecycle**: Automatyczne przenoszenie starych danych
- **Recall**: Przywrócenie danych z chmury
- **Cost Optimization**: Redukcja kosztów storage

### Krok 1: Konfiguracja Cloud Profile

W DD System Manager:

1. **System > Cloud Tier > Cloud Profiles**
2. **New Profile**
3. **Name**: my-amazon-s3 lub my-azure
4. **Type**: Amazon S3, Microsoft Azure, EMC ECS, etc.
5. **Credentials**:
   - Access Key / Service Principal
   - Secret Key / Password
   - Bucket / Container

Przykład ECS:

```
Profile: dell-ecs
Type: EMC ECS
Endpoint: ecs.example.com
Access Key: AKIAIOSFODNN7EXAMPLE
Secret Key: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Bucket: dd-archive
```

### Krok 2: Tworzenie Cloud Unit

W DD System Manager:

1. **Storage > Cloud Units**
2. **New Unit**
3. **Name**: archive-unit
4. **Profile**: my-amazon-s3
5. **Bucket**: dd-tier-bucket
6. **Tier Policy**: Automatic
7. **Retention**: Wg potrzeb
8. Zapisać

### Krok 3: Data Movement

Konfiguracja polityki warstwowania:

```bash
system> cloud-tier policy set /datadomain/mtree1 \
  --cloud-unit=archive-unit \
  --inactive-threshold=30days \
  --automatic=enabled
```

Polecenia Data Movement:

```bash
# Ustawić politykę
system> cloud-tier policy set [OPTIONS]

# Rozpocząć warstwowanie
system> cloud-tier start /datadomain/mtree1

# Obserwować progress
system> cloud-tier watch /datadomain/mtree1

# Status
system> cloud-tier status /datadomain/mtree1

# Przywrócić z chmury (Recall)
system> cloud-tier recall /datadomain/mtree1 --path=/path/to/files --priority=high

# Raport warstwowania
system> file-report cloud-tier /datadomain/mtree1
```

### Krok 4: Integracja z Commvault

W Storage Policy:

1. **Protect > Manage > Policies > Storage Policies**
2. **Primary Copy**: DD Boost/CIFS/NFS Library
3. **Secondary Copy**:
   - **Type**: Cloud Library lub Vault
   - **Destination**: Cloud Unit
   - **Data Movement**: Automatic (wg. policy)
4. Zapisać

---

## WORM / Retention Lock

WORM (Write Once Read Many) zapewnia compliance z wymogami archiwizacyjnymi.

### Włączenie DD Retention Lock

Na urządzeniu DD przed włączeniem WORM w CommCell:

```bash
# Włączyć Retention Lock
system> retention-lock enable

# Wybrać tryb: Governance or Compliance
system> retention-lock config set mode=governance

# Lub
system> retention-lock config set mode=compliance

# Weryfikacja
system> retention-lock status
```

### Różnice między trybami

| Atrybuty | Governance | Compliance |
|----------|-----------|-----------|
| Administratorski override | ✓ | ✗ |
| Usunięcie MTree | ✓ | ✗ |
| Zmiana retention | ✓ (jeśli < max) | ✗ |
| Delete after retention | Automatic | Automatic |
| Kluczowe zastosowanie | Elastyczne archiwum | Regulatory compliance |

### Konfiguracja w Commvault

W Storage Policy:

1. **Protect > Manage > Policies > Storage Policies**
2. **Primary Copy > Retention Rules**:
   - **Retention Period**: Min 7 dni
   - **Lock days**: Między min a max
   - **Enable WORM**: YES
3. Zapisać

### Ważne uwagi

1. **Retention Lock Date**: Ustalone przy backup'ie
2. **DD Automatic Retention Lock**: Nie obsługiwane (manual only)
3. **Lock Days Calculation**:
   - Minimum retention < 7 dni (możliwe)
   - Maximum retention = 2x minimum + 1 dzień (min.)
4. **Example**: Min=30, Max=61 dni
5. **Delete Request**: Po upłynięciu lock period automatycznie usunięte

---

## Konwersja biblioteki

Konwersja z DD Disk Library (tradycyjny) na DD Boost Access Library.

### Metoda 1: CIFS/NFS Share

Najprostsza metoda:

1. Stary backup na CIFS/NFS share
2. Nowy library z DD Boost
3. Copy danych między libraries (aux copy)

### Metoda 2: BoostFS Direct

Dla Client Direct:

1. Stary library na CIFS/NFS
2. BoostFS mount na Secondary Copy
3. Migrate z BoostFS library
4. Promuj BoostFS do Primary

### Metoda 3: DiskLibMigration Script

Commvault dostarcza script do migracji:

```powershell
# Uruchomić na CommServe
C:\Program Files\Commvault\Base\DiskLibMigration.ps1 `
  -OldLibrary "OLD_DD_LIBRARY" `
  -NewLibrary "NEW_DDBOOST_LIBRARY" `
  -Transfer "FULL"
```

### Proces migracji

1. **Backup nowej biblioteki**: Zatwierdzić, że nowa DD Boost library jest dostępna
2. **Aux Copy**: Włączyć aux copy na Storage Policy
3. **Copy Manager**: Monitor w Job Controller
4. **Validation**: Weryfikować backup jobs na nowej library
5. **Switchover**: Zmienić Storage Policy na nową library
6. **Cleanup**: Usunąć stara library

---

## Tuning Commvault

Optymalizacja parametrów Commvault dla DD.

### Default Block Size

Dla DDBoost Access (Media Direct):

```
Block Size: 512 KB (domyślnie)
Optimal Size: 512 KB do 1 MB
Setting: CommCell Console > Control Panel > Server > Data Protocols
```

### Magnetic Max File Size

Dla DDBoost Client (Client Direct):

```
Max File Size: 4 GB (limit wirtualnej taśmy)
Change via: Global Configuration > QMagic
Parameter: CV_NMAGFILESZ (w bytes)
Value: 4294967296 (4GB)
```

### Readers/Writers

Optymalna liczba stream'ów:

```
Number of Data Readers: 2-4 (zalecane)
Number of Writers: 1-2
Setting: Storage Policy > Primary Copy > Advanced Options
```

### Network Buffer

Dla optymalizacji sieci:

```
Socket Buffer Size: 65536 bytes (dom{�lnie)
Optimize for: High latency networks (WAN): 1MB
Low latency networks (LAN): 512KB
```

### Dedup Settings

```
CV Dedup Age: 90 dni (dom{�lnie)
Dedup Store Location: SSD (bardzo zalecane)
Index Cache: Memory (RAM based)
```

---

## Rozwiązywanie problemów i wskazówki

### Control Path Failover via DNS

**Problem**: Failover nie działa dla poleceń kontrolnych.

**Rozwiązanie**: Używać DNS Round-Robin dla hostname DD:

```dns
dd.example.com.  IN  A  192.168.1.10
dd.example.com.  IN  A  192.168.1.11
dd.example.com.  IN  A  192.168.1.12
```

**Zalecenie**: Zawsze konfigurować DNS RR dla redundancji.

### Commvault Share Button vs DD Address

**Problem**: Przycisk "Share" w Commvault nie dodaje adresów DD.

**Info**: Share button jest do dzielenia się storage z innymi MediaAgentami, NIE do dodawania adresów DD.

**Prawidłowa metoda**:
1. Konfigurować Storage Library → Add Devices
2. Lub dodać DD address w Storage Library Properties

### DD Boost Performance Issues

**Problem**: Niska prędkość backup'u.

**Diagnostyka**:
```bash
# Na DD
system> dd-boost stats show
system> network interface stats

# Na MediaAgent
netstat -anp | grep DD-IP
```

**Rozwiązania**:
- Zmienić compression: OFF dla DD Boost
- Zwiększyć readers (2→4)
- Sprawdzić network MTU (1500 bytes)
- Zweryfikować ifgroup load balancing

### DD Storage Full

**Problem**: DD space wyczerpany.

**Sprawdzenie**:
```bash
system> filesys show
system> mtree show /datadomain/mtree1
system> admin disk show
```

**Rozwiązania**:
- Zwiększyć retention policy (starsze backup'i usuwane)
- Włączyć Cloud Tier dla archiwizacji
- Dodać storage (jeśli możliwe)
- Sprawdzić deduplikację (czy działa)

### VTL Library Not Detected

**Problem**: DD VTL nie pokazuje się w Commvault.

**Rozwiązanie**:
1. Sprawdzić FC connectivity:
   ```
   lspci | grep -i "Fibre Channel"
   fcstat -il
   ```
2. Zweryfikować LUN mapping na DD
3. Rescan devices w Commvault:
   ```
   CommCell Console > Protect > Manage > Storage > Detect Devices
   ```
4. Restart Commvault services

### CIFS/NFS Mount Issues

**Problem**: MediaAgent nie może mountować DD share.

**Diagnostyka**:
```bash
# Test connectivity
ping DD-HOSTNAME

# Test CIFS/SMB
smbclient -L \\\\DD-HOSTNAME\\backup_cifs

# Test NFS
showmount -e DD-HOSTNAME

# Try mount
mount -t cifs //DD-HOSTNAME/backup_cifs /mnt/dd -u user,pass
```

**Rozwiązania**:
- Sprawdzić firewall (445 dla CIFS, 2049 dla NFS)
- Zweryfikować credentials
- Sprawdzić eksporty/shares na DD
- Restart CIFS/NFS na DD

### DD Boost Client Lockbox Issues

**Problem**: Lockbox authentication failure.

**Rozwiązanie**:
```powershell
# Windows - reset lockbox
"C:\Program Files\EMC\DDBoostClient\bin\ddboostclient.exe" lockbox --delete

# Recreate
"C:\Program Files\EMC\DDBoostClient\bin\ddboostclient.exe" lockbox `
  --user=boostfs-user `
  --password=PASSWORD `
  --host=DD-HOSTNAME
```

### Deduplication Not Working

**Problem**: Dedup ratio niski, dane rosną.

**Sprawdzenie**:
```
CommCell Console > Monitor > Reports > Backup > Dedupdb Stats
```

**Rozwiązania**:
- Sprawdzić CV Dedup setting (Enable? Retention?)
- DD Boost: Sprawdzić DD dedup (ddboost status)
- Zwiększyć sample size dla małych plików
- Sprawdzić data patterns (low entropy = low ratio)

---

## Źródła i dokumentacja

### Dell PowerProtect DD Dokumentacja

- [Dell PowerProtect DD Operating System](https://www.dellemc.com/en-us/storage/data-protection/powerprotect-dd/)
- [DDOS 7.8 Administrator Guide](https://www.dell.com/support/home/product-support/product/powerprotect-dd/manuals)
- [DD Replicator Configuration Guide](https://support.dellemc.com/)
- [DD Cloud Tier Documentation](https://support.dellemc.com/)

### Commvault Dokumentacja

- [Commvault Backup and Recovery](https://documentation.commvault.com/)
- [DD Boost Integration Guide](https://documentation.commvault.com/commvault/)
- [Storage Library Configuration](https://documentation.commvault.com/)
- [Best Practices for Data Protection](https://documentation.commvault.com/)

### Artykuły techniczne

- EMC: DataDomain Deduplication Technology
- Commvault: DD Boost Access vs Client Direct
- Dell: WORM Compliance with PowerProtect DD
- Industry: Backup Best Practices for DD

### Wsparcie i społeczność

- [Dell EMC Community](https://community.emc.com/)
- [Commvault Community](https://community.commvault.com/)
- [GitHub: commvault-datadomain](https://github.com/)

---

## Wersja dokumentacji

- **Wersja**: 1.0
- **Data**: 2026-03-31
- **Zakres**: Commvault 11.30.x - 11.32.x, DDOS 6.1 - 7.8+
- **Autor**: Dokumentacja techniczna
- **Język**: Polski

**Ostatnia aktualizacja**: 2026-03-31

---

> Dokumentacja ta ma charakter informacyjny. Zawsze konsultuj się z oficjalną dokumentacją Dell i Commvault oraz doradcami technicznymi przed implementacją w środowisku produkcyjnym.
