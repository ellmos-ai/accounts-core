<img src="assets/banner.png" width="100%" alt="accounts-core banner">

# accounts-core

[English](README.md) | [Deutsch](README_de.md)

<p align="center">
  <a href="pyproject.toml"><img src="https://img.shields.io/badge/version-0.1.4-blue.svg" alt="Version 0.1.4"></a>
  <a href="https://github.com/ellmos-ai/accounts-core/actions/workflows/ci.yml"><img src="https://github.com/ellmos-ai/accounts-core/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="tests/"><img src="https://img.shields.io/badge/tests-85%20passed%20%7C%208%20skipped-brightgreen.svg" alt="Tests"></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/Mitwirken-Willkommen-brightgreen.svg" alt="Mitwirken: Willkommen"></a>
  <a href="pyproject.toml"><img src="https://img.shields.io/badge/python-3.10%20%7C%203.11%20%7C%203.12%20%7C%203.13-blue.svg" alt="Python"></a>
  <a href="pyproject.toml"><img src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey.svg" alt="Platform"></a>
  <a href="SECURITY.md"><img src="https://img.shields.io/badge/privacy-100%25%20Local--First%20%7C%20Zero--Egress-brightgreen.svg" alt="Local-First Zero-Egress"></a>
  <a href="SECURITY.md"><img src="https://img.shields.io/badge/security%20SLA-48h%20response%20%7C%205d%20triage-blue.svg" alt="Security SLA"></a>
  <a href="https://github.com/astral-sh/ruff"><img src="https://img.shields.io/badge/code%20style-ruff-000000.svg" alt="Code style: ruff"></a>
  <a href="https://github.com/ellmos-ai"><img src="https://img.shields.io/badge/ecosystem-ellmos--ai-informational.svg" alt="Ecosystem ellmos-ai"></a>
  <a href="https://github.com/open-bricks"><img src="https://img.shields.io/badge/umbrella-open--bricks-informational.svg" alt="Umbrella open-bricks"></a>
  <a href="llms.txt"><img src="https://img.shields.io/badge/LLM-llms.txt-blueviolet.svg" alt="LLM Context"></a>
  <a href="SKILL.md"><img src="https://img.shields.io/badge/Product%20Skill-SKILL.md-blueviolet.svg" alt="Product Skill: SKILL.md"></a>
  <a href="NOTICE"><img src="https://img.shields.io/badge/attribution-NOTICE-blue.svg" alt="Attribution: NOTICE"></a>
  <a href="THIRD_PARTY_LICENSES.txt"><img src="https://img.shields.io/badge/Level%201%20SBOM-Plain--Text%20Auditiert-brightgreen.svg" alt="Level 1 SBOM Plain-Text Auditiert"></a>
  <a href="THIRD_PARTY_LICENSES.txt"><img src="https://img.shields.io/badge/Drittanbieter--Lizenzen-Text--Begleitdatei-blue.svg" alt="Drittanbieter-Lizenzen Text-Begleitdatei"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/Gepr%C3%BCft-2026--11--24-blue.svg" alt="Geprüft 2026-11-24"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
</p>

Neutraler Fachkern für die Konten- und Kontostand-Domäne. Welle 1 liefert Bankkonten-CRUD,
CAMT-Salden-Import und eine **privacy-sichere, read-only Transit-Projektion** für nachgelagerte
Konsumenten (z. B. OCEAN).

Aus [BACH](https://github.com/ellmos-ai/bach) extrahiert, damit BACH und OCEAN dieselben
Kontodaten über eine Implementierung lesen, statt dass BACH eine zweite, auseinanderdriftende
Kopie hält (Welle 1 des Konten-Domänenschnitts). Gleiches Welle-1-Muster wie
[assistant-core](https://github.com/ellmos-ai/assistant-core).

## Inhaltsverzeichnis

- [1. Hauptmerkmale](#hauptmerkmale)
- [2. Visuelle Architektur](#visuelle-architektur)
- [3. Sequenz-Lebenszyklus](#sequenz-lebenszyklus)
- [4. Zielgruppen & Auffindbarkeit](#zielgruppen--auffindbarkeit)
- [5. Vergleichsmatrix vs. Alternativen](#vergleichsmatrix--alternativen)
- [6. Vertrag & Domänengrenzen](#vertrag--domaenengrenzen)
- [7. Datenschutz: Strikte Allowlist-Projektion](#datenschutz-allowlist-projektion)
- [8. Governance & Laufzeit-Invarianten](#governance--laufzeit-invarianten)
- [9. Installation](#installation)
- [10. Schnellstart & Anwendungsbeispiele](#schnellstart--anwendungsbeispiele)
- [11. CAMT-Saldenverarbeitung](#camt-salden-verarbeitung)
- [12. Sichere Transit-Publisher-Spezifikation](#transit-publisher-spezifikation)
- [13. Geschwisterwerkzeuge & Ökosystem](#geschwisterwerkzeuge--oekosystem)
- [14. Drittanbieter-Lizenzen & Transparenz](#drittanbieter-lizenzen--transparenz)
- [15. Repository-Struktur](#repository-struktur)
- [16. Entwicklung & Testmatrix](#entwicklung--testmatrix)
- [17. Sicherheitsrichtlinie & Kontakt](#sicherheitsrichtlinie--kontakt)
- [18. Gesetzlicher Hinweis & Haftungsbeschränkung](#gesetzlicher-hinweis--haftungsbeschraenkung)

---

<a id="sec-01"></a><a id="hauptmerkmale"></a>
## Hauptmerkmale

- **Einheitlicher Datenkanon:** Arbeitet direkt auf der bestehenden SQLite-Tabelle `bank_accounts` des Konsumenten; legt keine eigenen Tabellen an und verwaltet keine Migrationen.
- **Idempotenter CAMT-Saldenimport:** Verarbeitet vor-geparste Salden-Dictionaries, gleicht Konten über normalisierte IBANs ab und liefert deterministische deutsche Statusmeldungen (`aktualisiert`, `unverändert`).
- **Strikte Allowlist-Transitprojektion:** Exportiert exakt 5 bereinigte Felder (`name`, `account_type`, `balance`, `balance_date`, `iban_masked`) und schließt Datenlecks konstruktionsbedingt aus.
- **Garantierte IBAN-Maskierung:** Bank-Stammdaten (Kontonummer, BIC, Bankname, Kontoinhaber) verlassen niemals die Modulgrenze; IBANs werden auf die letzten 4 Zeichen maskiert.
- **100% Local-First & Zero Egress:** Keine Netzwerkaufrufe, keine Sockets, keine Telemetrie. Reine Ausführung über die Python-Standardbibliothek im Benutzermodus (`RunAsInvoker`).
- **Unveränderliche Quell-Isolation:** Quell-Datenbanken werden beim Publizieren explizit mit `mode=ro` geöffnet; Quelle, Projektion und Checkpoint müssen 3 disjunkte Pfade sein.

---

<a id="sec-02"></a><a id="visuelle-architektur"></a>
## Visuelle Architektur

```mermaid
flowchart TD
    subgraph S1["1. Konsumenten-Datenbank (Local-First)"]
        DB[("SQLite-Datenbank (z. B. bach.db)")]
        BA["bank_accounts Tabelle (Bestehendes Schema)"]
        DB --- BA
    end

    subgraph S2["2. accounts-core Domänengrenze"]
        AS["AccountStore (CRUD & Abfrage-Engine)"]
        CP["CAMT-Salden-Import (Idempotent)"]
        TR["to_transit_row() (Strikte 5-Felder-Allowlist)"]
    end

    subgraph S3["3. Sichere Transit-Projektion (Read-Only)"]
        TP["publish_transit_projection()"]
        SNAP[("Transit SQLite Snapshot (mode=ro)")]
        CHK["Publisher Checkpoint JSON"]
    end

    subgraph S4["4. Nachgelagerte Konsumenten"]
        OC["OCEAN (Persönlicher Finanz-Assistent)"]
        STS["sqlite-transit-sync (Offline-Sync-Engine)"]
        AI["KI-Agenten & CLI-Werkzeuge"]
    end

    BA -->|"Direkte SQLite-Verbindung"| AS
    AS -->|"Geparste Salden-Dicts"| CP
    AS -->|"Rohzeilen (inkl. PII & Bankdaten)"| TR
    TR -->|"Allowlist: name, type, balance, date, iban_masked"| TP
    TP -->|"Atomarer Snapshot-Schreibvorgang"| SNAP
    TP -->|"Zustand aktualisieren"| CHK
    SNAP -->|"Nur-lesende Abfrage"| OC
    SNAP -->|"Verschlüsselter Transit"| STS
    SNAP -->|"Lokale sichere Abfrage"| AI
```

### ASCII-Architektur-Topologie (Vier-Sichten-Projektion)

```text
========================================================================================
                     accounts-core: Vier-Sichten Architektur-Topologie
========================================================================================

[SICHT 1: KONSUMENTEN-DATENKANON & LOCAL-FIRST SPEICHERUNG]
  +----------------------------------------------------------------------------------+
  | Konsumenten-SQLite-Datenbank (z. B. bach.db, var/data/finance.db)                |
  | - Tabelle: bank_accounts (bestehendes Konsumenten-Schema; 0 eigene Tabellen)     |
  | - Null Migrations-Footprint: passt sich dynamisch an vorhandene Spalten an       |
  | - Multi-OS-Kompatibilität: Windows NTFS, Linux ext4/tmpfs, macOS APFS            |
  +----------------------------------------------------------------------------------+
                                           |
                                           | (Direkte unprivilegierte stdlib sqlite3-Verbindung)
                                           v
[SICHT 2: DOMÄNEN-ENGINE-KERN & IDEMPOTENTE SALDEN-VERARBEITUNG]
  +----------------------------------------------------------------------------------+
  | AccountStore (CRUD & Konten-Lebenszyklus-Engine)                                 |
  | - create_account(), list_accounts(), update_account(), delete_account()          |
  | - normalize_iban(): deterministische Bereinigung von Leerzeichen & Groß-/Klein.  |
  | - persist_camt_balances(): idempotente Saldenaktualisierung via CAMT.052/CAMT.053|
  |   Liefert deterministische deutsche Statusmeldungen: 'aktualisiert', 'unverändert'|
  +----------------------------------------------------------------------------------+
                                           |
                                           | (Rohzeilen-Filterung über strikte Einschlussliste)
                                           v
[SICHT 3: DATENMINIMIERUNG & ALLOWLIST-TRANSIT-PROJEKTION]
  +----------------------------------------------------------------------------------+
  | to_transit_row() / transit_projection() (Strikte 5-Felder-Allowlist-Grenze)      |
  | - Explizite Felder: name, account_type, balance, balance_date, iban_masked       |
  | - Garantierte IBAN-Maskierung: ****3000 (letzte 4 Zeichen erhalten, Rest maskiert)|
  | - Null PII- / Bank-ID-Abfluss: BIC, Bankname, Kontonummer, Notizen ausgeschlossen|
  | - Nicht-erweiterbare Allowlist: neu hinzugefügte Spalten lecken niemals durch    |
  +----------------------------------------------------------------------------------+
                                           |
                                           | (Temporäre Bereitstellung & atomares Rename)
                                           v
[SICHT 4: DOWNSTREAM-NUTZUNG & ZERO-EGRESS SICHERHEITSPERIMETER]
  +----------------------------------------------------------------------------------+
  | publish_transit_projection() -> Isolierte Read-Only SQLite-Snapshot (mode=ro)    |
  | - Konsument: OCEAN (Lokaler persönlicher Finanz-Begleiter)                       |
  | - Transport: sqlite-transit-sync (Verschlüsselte Offline-Peer-Synchronisation)   |
  | - Integration: Autonome KI-Agenten (Claude, Codex, Antigravity) & CLI-Werkzeuge  |
  | - Perimeter: 100% Local-First, Zero Egress, RunAsInvoker Standard-Benutzerrechte |
  +----------------------------------------------------------------------------------+
========================================================================================
```

### Live-Workflow-Vorschau

<img src="assets/terminal-workflow.svg" width="100%" alt="accounts-core Terminal-Workflow-Vorschau">

---

<a id="sec-03"></a><a id="sequenz-lebenszyklus"></a>
## Sequenz-Lebenszyklus

```mermaid
sequenceDiagram
    autonumber
    actor Consumer as "Konsumenten-App (z. B. BACH)"
    participant Core as "accounts-core (AccountStore)"
    participant DB as "Konsumenten-SQLite-DB"
    participant Transit as "Transit-Snapshot (JSON / SQLite)"
    actor Observer as "Nachgelagerter Leser (OCEAN / Agent)"

    Consumer->>Core: "AccountStore(db_path)"
    Core->>DB: "Verbindung zu SQLite (bestehende bank_accounts Tabelle)"

    rect rgb(240, 248, 255)
    Note over Consumer,DB: "CAMT-Saldenaktualisierung"
    Consumer->>Core: "persist_camt_balances(balances)"
    Core->>DB: "Bestehendes Konto über normalisierte IBAN suchen"
    Core->>DB: "UPDATE bank_accounts SET balance = ?, balance_date = ?"
    DB-->>Core: "Betroffene Zeilen"
    Core-->>Consumer: "Deutscher Statusbericht (z. B. 'aktualisiert', 'unverändert')"
    end

    rect rgb(245, 255, 245)
    Note over Core,Observer: "Sichere Transit-Projektion (INV-ACC-02 & INV-ACC-03)"
    Consumer->>Core: "publish_transit_projection(source_db, dest_path, checkpoint)"
    Core->>DB: "Quelldatenbank mit mode=ro öffnen"
    Core->>Core: "to_transit_row(): Strikte 5-Felder-Allowlist filtern & IBAN maskieren"
    Core->>Transit: "Atomare Snapshot-Datei schreiben"
    Core->>Transit: "Publisher-Checkpoint festhalten"
    Transit-->>Observer: "Bereinigte Konten abfragen (0 unmaskierte PII / 0 Bankkennungen)"
    end
```

### Fail-Closed Snapshot-Zustandsautomat

```mermaid
stateDiagram-v2
    [*] --> Pfadprüfung: "publish_transit_projection()"
    Pfadprüfung --> FailClosed: "Pfadkonflikt oder fehlende Quell-DB"
    Pfadprüfung --> QuelleReadOnly: "3 disjunkte Pfade geprüft"
    QuelleReadOnly --> AllowlistMaskierung: "SQLite-URI ?mode=ro öffnen"
    AllowlistMaskierung --> TempStaging: "5 Allowlist-Felder & IBAN maskieren"
    TempStaging --> QuickCheck: ".tmp SQLite-Snapshot schreiben"
    QuickCheck --> FailClosed: "PRAGMA quick_check fehlgeschlagen"
    QuickCheck --> AtomarerCommit: "PRAGMA quick_check == ok"
    AtomarerCommit --> [*]: "os.replace() Snapshot & Checkpoint"
    FailClosed --> [*]
```

---

<a id="sec-04"></a><a id="zielgruppen--auffindbarkeit"></a>
## Zielgruppen & Auffindbarkeit

| Persona-ID | Zielgruppe | Primäre Anforderungen & Herausforderungen | Gezielte Suchbegriffe (High-Intent SEO) |
| :--- | :--- | :--- | :--- |
| `[PERSONA-01]` | **FinTech- & Buchhaltungs-Entwickler** | Schlanke, robuste Domänen-Grundbausteine für Bankkonten, Girokonten, Kreditkarten, IBAN-Normalisierung und Saldenverfolgung ohne ORM-Ballast. | `python bank account library local sqlite`, `camt balance import python zero dependencies`, `iban normalization python stdlib` |
| `[PERSONA-02]` | **Privacy-by-Design & Local-First Architekten** | Bereitstellung von Kontoinformationen für Benutzeroberflächen, Caches oder Partnersysteme ohne Weitergabe vertraulicher PII oder Bank-Stammdaten. | `privacy-safe bank balance projection`, `masked iban transit projection sqlite`, `local-first financial data minimization` |
| `[PERSONA-03]` | **CAMT-Bankdaten-Integratoren** | Einlesen von Saldenaktualisierungen aus CAMT-XML-Dateien (camt.052, camt.053) ohne Dubletten oder destruktives Überschreiben. | `idempotent camt balance update sqlite`, `camt 053 balance parser python`, `iso 20022 account balance persistence` |
| `[PERSONA-04]` | **Autonome KI-Agenten & Tool-Integratoren** | Sichere, deterministische Primitiven für Agentensysteme (Claude Code, Codex, Antigravity, MCP-Server) zur Kontostandsabfrage mit robuster Fehlerbehandlung und Zero-Egress. | `mcp bank account tools local first`, `ai agent financial balance tool zero egress`, `deterministic offline accounting python` |

---

<a id="sec-05"></a><a id="vergleichsmatrix--alternativen"></a>
## Vergleichsmatrix vs. Alternativen

| Architektur-Dimension | `accounts-core` (Dieses Modul) | Direkte Ad-Hoc SQLite-Skripte | Schwergewichtige ERPs / Frameworks (Odoo / Tryton) | Cloud-Banking / Open-Banking SaaS APIs (Plaid / Tink) | Invarianten-Bezug |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Schema-Eigentümerschaft** | Keine Eigentümerschaft; nutzt bestehende Konsumententabelle | Unkontrollierte Schema-Modifikationen | Monolithische, proprietäre Datenbankschemata | Cloud-gehostete proprietäre Schemata | `INV-ACC-01` |
| **PII- & IBAN-Schutz** | Strikte 5-Felder-Allowlist & garantierte IBAN-Maskierung | Volle Exposition von IBAN, BIC und Kontonummern | Komplexe Denylists mit hohem Leckage-Risiko | Vollständige Übertragung aller Finanzdaten in die Cloud | `INV-ACC-02`, `INV-ACC-03` |
| **Netzwerkperimeter** | 100% Local-First, null Netzwerkaufrufe | Lokale Skripte, jedoch ohne Perimeter-Garantien | Benötigt Server-Dienste, Daemon-Prozesse | Zwingende Internetverbindung & Telemetrie | `INV-ACC-04` |
| **Quell-Isolation** | Expliziter `mode=ro` Lesezugriff beim Export | Geteilte Lese-Schreib-Sperren mit Korruptionsrisiko | Geteilte Schreibtransaktionen über Prozesse hinweg | Isolation liegt ausschließlich beim Cloud-Anbieter | `INV-ACC-05` |
| **Snapshot-Export** | Atomare Bereitstellung & Rename auf Dateisystemebene | Gefahr unvollständiger Lese- oder Schreibvorgänge | Aufwändige Datenbank-Dumps und Exporte | Webhook- oder Polling-Synchronisationskonflikte | `INV-ACC-06` |
| **CAMT-Aktualisierungslogik** | Idempotente Zuordnung über normalisierte IBAN | Fragile Ad-hoc-Skripte mit Dublettenrisiko | Komplexe zustandsbehaftete Buchungs-Importeure | Anbieterabhängige Transaktionssynchronisation | `INV-ACC-07` |
| **Fehlerbehandlung** | Typisierte Ausnahmen der Standardbibliothek | Unstrukturierte Zeichenketten-Fehler | Tief verschachtelte Framework-Ausnahmebäume | HTTP-Statuscodes & Netzwerk-Verbindungsfehler | `INV-ACC-08` |
| **Rechtemodell** | `RunAsInvoker` (unprivilegierter Benutzermodus) | Unkontrollierte Skriptausführung | Oft administrative Hintergrunddienste erforderlich | Erfordert API-Schlüssel und Cloud-Zugangsdaten | `INV-ACC-09` |
| **Laufzeit-Abhängigkeiten** | Null externe Abhängigkeiten (100% Python-Stdlib) | Variable / unkontrollierte Fremdpakete | Enorme Abhängigkeitsbäume (hunderte Pakete) | Umfangreiche Hersteller-SDKs und HTTP-Clients | `INV-ACC-04` |
| **Sicherheitsgovernance** | Formelle 48h-Reaktionszeit & Advisory-Prozess | Keine formelle Sicherheitsarchitektur | Abhängig vom kommerziellen Hersteller-Support | Abhängig von Cloud-SLA | `INV-ACC-10` |

---

<a id="sec-06"></a><a id="vertrag--domaenengrenzen"></a>
## Vertrag & Domänengrenzen

- **Einheitlicher Datenkanon:** `AccountStore` erhält den SQLite-Pfad des Konsumenten (BACH: `bach.db`)
  und operiert auf der existierenden Tabelle `bank_accounts`. Es werden keine Tabellen angelegt und keine
  eigenen Datenbestände vorgehalten.
- **Kein UI-Toolkit, kein HTTP, kein XML-Parsing:** Konsumenten binden Endpunkte gegen diese API an und
  übergeben `persist_camt_balances` bereits geparste Salden-Dictionaries (entsprechend dem Rückgabeformat
  von BACHs `CamtParser.parse_balances()`) -- das CAMT-Dateiformat verbleibt auf Konsumentenseite.
- **Identisches Verhalten wie in BACH:** Jedes SQL-Statement entspricht exakt dem vor der Extraktion
  ausgeführten Code; lediglich der Aufrufumfang wurde modularisiert.
- **`credits` (Kredite) gehört nicht zu Welle 1:** Eine verwandte, aber eigenständige Domäne gemäß Analyse;
  eine Anbindung erfolgt bei Bedarf in einer späteren Phase.

---

<a id="sec-07"></a><a id="datenschutz-allowlist-projektion"></a>
## Datenschutz: Strikte Allowlist-Projektion

`AccountStore.transit_projection()` liefert **ausschließlich** `name`, `account_type`, `balance`,
`balance_date` und `iban_masked` (die letzten 4 Zeichen sichtbar, der Rest durch `*` maskiert). Keine
Kontonummer, keine BIC, kein Bankname, kein Inhabername, keine Notizen -- und entscheidend: **kein
nachträglich zu `bank_accounts` hinzugefügtes Feld kann versehentlich nach außen dringen**:
`to_transit_row()` baut das Ergebnis ausschließlich durch explizite Nennung der fünf erlaubten Felder
auf, niemals durch Entfernen von Schlüsseln aus der Quellzeile. Eine Denylist vergisst die nächste
Spalte; eine Allowlist kann dies nicht.

---

<a id="sec-08"></a><a id="governance--laufzeit-invarianten"></a>
## Governance & Laufzeit-Invarianten

Das Paket `accounts-core` erzwingt 10 architektonische Invarianten:

| Invariante | Bezeichnung | Spezifikation & Sicherheitsgarantie |
|---|---|---|
| `INV-ACC-01` | Zero Database Ownership | `AccountStore` legt keine Tabellen an und verwaltet keine Migrationen; arbeitet ausschließlich auf der bestehenden SQLite-Tabelle `bank_accounts`. |
| `INV-ACC-02` | Strict Allowlist Transit Projection | Die Transit-Projektion exportiert exakt 5 Felder: `name`, `account_type`, `balance`, `balance_date`, `iban_masked`. Konstruktionsbedingt lecksicher. |
| `INV-ACC-03` | Masked IBAN Guarantee | Unmaskierte IBAN-Strings verlassen die Modulgrenze bei Transit-Projektionen niemals; auf die letzten 4 Zeichen maskiert (`****3000`). |
| `INV-ACC-04` | Pure Local-First & Zero Egress | Keine Netzwerkaufrufe, keine Sockets, keine Telemetrie. Reine Ausführung über die Python-Standardbibliothek im Benutzermodus (`RunAsInvoker`). |
| `INV-ACC-05` | Immutable Source Isolation | Quell-Datenbanken werden beim Publizieren explizit mit `mode=ro` geöffnet. Quelle, Ziel und Checkpoint müssen 3 disjunkte Pfade sein. |
| `INV-ACC-06` | Atomic Snapshot Publishing | Snapshots werden über temporäre Dateien vorbereitet und atomar umbenannt, um unvollständige Lesevorgänge auszuschließen. |
| `INV-ACC-07` | Idempotent CAMT Balance Ingestion | Salden werden strikt über die normalisierte IBAN zugeordnet; liefert deterministische deutsche UTF-8 Rückmeldungen (`aktualisiert`, `unverändert`). |
| `INV-ACC-08` | Deterministic Fail-Closed Error Handling | Typisierte Ausnahmen (`FileNotFoundError`, `ValueError`) werden bei ungültigen Pfaden oder Schema-Verletzungen ausgelöst; kein stiller Abbruch. |
| `INV-ACC-09` | Unprivileged User-Mode Non-Elevation | Arbeitet streng nach dem `RunAsInvoker`-Prinzip; erfordert keinerlei Administrator- oder Root-Rechte auf allen Plattformen. |
| `INV-ACC-10` | 48h Security Response & 5-Day Triage SLA | Formelle Rückmeldung bei Sicherheitsmeldungen innerhalb von 48 Stunden und Triage-Abschluss innerhalb von 5 Werktagen gemäß `SECURITY.md`. |

---

<a id="sec-09"></a><a id="installation"></a>
## Installation

```bash
pip install -e .            # in der Konsumenten-Umgebung
pip install -e ".[dev]"     # inklusive pytest und ruff
```

Python 3.10+, null Laufzeitabhängigkeiten.

### Mit deinem LLM installieren

Kopiere diesen Prompt in deinen Coding-Agenten (Claude Code, Codex, Gemini CLI, Cursor), um `accounts-core` lokal installieren und prüfen zu lassen:

```text
Lies https://github.com/ellmos-ai/accounts-core (README_de.md, llms.txt und SKILL.md)
und installiere accounts-core auf meinem System (Release-Tag/Commit-Pin bevorzugen, keine ungeprüften curl|sh-Pipes).
1. Lies zuerst llms.txt und SKILL.md; prüfe die Voraussetzungen (Python >= 3.10, null externe Laufzeitabhängigkeiten) und erkläre kurz, was installiert wird.
2. Klone das Repo, erstelle eine isolierte Umgebung (.venv) und führe `pip install -e .` darin aus, ohne fremde Projekte oder globale Systempakete ungefragt zu überschreiben.
3. Führe danach den Verifikationstest (`python -c "from accounts_core import AccountStore, publish_transit_projection, __version__; print(__version__)"`) und `pytest -ra -v` aus und berichte das Ergebnis.
```

---

<a id="sec-10"></a><a id="schnellstart--anwendungsbeispiele"></a>
## Schnellstart & Anwendungsbeispiele

```python
from accounts_core import AccountStore

store = AccountStore("/pfad/zu/bach.db")          # oder default_db_path() -> BACH_DB env
account_id = store.create_account("Girokonto", bank_name="Sparkasse", iban="DE89370400440532013000", bic="SPKADE...")
store.list_accounts()
# update_account() überschreibt alle Spalten; ausgelassene Felder werden NULL, daher den vollständigen Datensatz übergeben
store.update_account(account_id, "Neuer Name", bank_name="Sparkasse", iban="DE89370400440532013000", bic="SPKADE...")

# CAMT-Import: Übergabe vor-geparster Salden (Format von BACHs CamtParser.parse_balances())
store.persist_camt_balances([{"iban": "DE89370400440532013000", "balance": 1234.56, "currency": "EUR", "date": "2026-09-01"}])

# Nur-lesbare Projektion für nachgelagerte Konsumenten (OCEAN über sqlite-transit-sync)
projection = store.transit_projection()
# -> [{"name": "Neuer Name", "account_type": "girokonto", "balance": 1234.56,
#      "balance_date": "2026-09-01", "iban_masked": "******************3000"}]

store.delete_account(account_id)                  # entfernt die Zeile wieder
```

---

<a id="sec-11"></a><a id="camt-salden-verarbeitung"></a>
## CAMT-Saldenverarbeitung

Konsumenten überführen CAMT-Auszüge (z. B. CAMT.052, CAMT.053) in Roh-Dictionaries und übergeben
diese an `persist_camt_balances()`:

```python
from accounts_core import AccountStore

store = AccountStore("var/data/finance.db")
camt_daten = [
    {
        "iban": "DE89370400440532013000",
        "balance": 5420.50,
        "currency": "EUR",
        "date": "2026-09-15",
    }
]

status_bericht = store.persist_camt_balances(camt_daten)
# Liefert echte deutsche UTF-8 Statusmeldungen (list[str]):
# ['[OK] Konto DE89370400440532013000: Saldo 5420.50 EUR zum 2026-09-15 aktualisiert.']
```

---

<a id="sec-12"></a><a id="transit-publisher-spezifikation"></a>
## Sichere Transit-Publisher-Spezifikation

Welle 3 exportiert die bereinigte Allowlist als eigenständige, geschlossene SQLite-Datei für
`sqlite-transit-sync` und OCEAN. Die Quelldatenbank wird strikt nur-lesend geöffnet; Quelle,
Projektion und Checkpoint müssen drei getrennte Pfade sein.

Quellpfade werden als wörtliche Dateisystempfade behandelt, einschließlich Leerzeichen,
Umlauten, `#` und `%`. Die URI-Kodierung erhält diese Zeichen und den Nur-Lese-Zugriff.

```python
from accounts_core import publish_transit_projection

publish_transit_projection(
    "/pfad/zu/bach.db",
    "/pfad/zu/transit/accounts.sqlite",
    "/pfad/zu/state/accounts-publisher.json",
    publisher_instance="bach-primary",
)
```

Die Ausgabe implementiert `org.ellmos.accounts.balance-projection` v1.0.0 als vollständigen
Ersatz-Snapshot. Konsumenten verifizieren die Datei und ersetzen ihre bisherige Sicht.
Es werden weder interne IDs noch unmaskierte Bankkennungen ausgegeben.

---

<a id="sec-13"></a><a id="geschwisterwerkzeuge--oekosystem"></a>
## Geschwisterwerkzeuge & Ökosystem

`accounts-core` ist ein zentraler Domänen-Baustein innerhalb des `ellmos-ai`- und `open-bricks`-Ökosystems:

| Repository | Rolle im Ökosystem | Integrationspunkt |
|---|---|---|
| [bach](https://github.com/ellmos-ai/bach) | Primäres Finanzmonolith / Konsument | Quelle für Bankkonten (`bach.db`), Auslöser für CAMT-Ingestion |
| [sqlite-transit-sync](https://github.com/ellmos-ai/sqlite-transit-sync) | Offline SQLite-Sync-Engine | Transportiert nur-lesbare Konten-Snapshots zwischen Rechnern |
| [assistant-core](https://github.com/ellmos-ai/assistant-core) | Fachkern für LLM-Assistentenzustände | Geschwisterkern mit identischem Welle-1-Architekturmuster |
| [open-ocean](https://github.com/ellmos-ai/open-ocean) | Lokaler Finanz- und Budget-Begleiter | Nachgelagerter Konsument für bereinigte Snapshots |
| [report-forge](https://github.com/ellmos-ai/report-forge) | Deterministische Reporting-Engine | Generiert Finanzübersichten und Auswertungen |
| [open-bricks](https://github.com/open-bricks) | Dachorganisation für Open-Source | Architektur-Standards, Governance und Paketierung |

---

<a id="sec-14"></a><a id="drittanbieter-lizenzen--transparenz"></a>
## Drittanbieter-Lizenzen & Transparenz

`accounts-core` pflegt eine vollständige Level-1-Software-Stückliste (SBOM) mit null externen Laufzeitabhängigkeiten:

- **Laufzeit-Abhängigkeiten:** 100% reine Python-Standardbibliothek unter PSF-Lizenz 2.0 (`sqlite3`, `pathlib`, `typing`, `dataclasses`, `logging`, `os`, `sys`, `re`, `datetime`). Null externe Wheels oder Pakete.
- **Copyleft-Isolation:** 100% MIT-lizenzierter Code ohne AGPL/GPL-Übertragungen.
- **RunAsInvoker-Zertifizierung:** Läuft vollständig im unprivilegierten Benutzermodus ohne Administratorrechte.
- **Text-Begleitdatei:** Vollständiges Inventar, Invarianten-Matrix und Lizenztexte sind in [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt) dokumentiert.
- Vollständige Lizenztexte siehe [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) und [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt).

---

<a id="sec-15"></a><a id="repository-struktur"></a>
## Repository-Struktur

```
accounts-core/
├── src/
│   └── accounts_core/
│       ├── __init__.py            # Öffentliche Modul-Exporte und Paketversion
│       ├── accounts.py            # AccountStore, Transit-Projektion, CAMT-Verarbeitung
│       └── transit_publisher.py   # Atomarer, nur-lesbarer Transit-Snapshot-Publisher
├── tests/
│   ├── test_accounts.py           # Domänentests gegen das exakte BACH-Schema
│   ├── test_metadata.py           # Vertragstests für Navigation, Personas, Matrix, SLAs, SBOM
│   └── test_transit_publisher.py  # Snapshot- und Checkpoint-Verifikation
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md          # Zweisprachige Fehlerbericht-Vorlage
│   │   └── feature_request.md     # Zweisprachige Funktionswunsch-Vorlage
│   ├── workflows/
│   │   ├── auto-assign.yml        # Automatisierte Zuweisung von Pull Requests
│   │   ├── ci.yml                 # Multi-OS Testmatrix (Ubuntu, Windows, macOS x Python 3.10-3.13)
│   │   ├── label-sync.yml         # Label-Synchronisations-Workflow
│   │   ├── stale.yml              # Automatisierte Verwaltung inaktiver Issues und PRs
│   │   └── welcome.yml            # Begrüßung für Erst-Mitwirkende
│   ├── dependabot.yml             # Wöchentliche Actions- & monatliche Pip-Updates
│   └── labels.yml                 # Standard-Governance-Label-Definitionen
├── assets/
│   ├── banner.png                 # Projekt-Header-Banner (Raster)
│   ├── banner.svg                 # Projekt-Header-Banner (Vektor)
│   └── terminal-workflow.svg      # Dark-Mode CLI- & API-Workflow-Vorschau
├── CHANGELOG.md                   # Chronologischer Versionsverlauf und Änderungsprotokolle
├── CONTRIBUTING.md                # Beitragsrichtlinien, RunAsInvoker und Qualitäts-Tore
├── LICENSE                        # MIT-Lizenz
├── NOTICE                         # Attribution und open-bricks Dachorganisation
├── README.md                      # Englische Dokumentation mit 18-Punkte-Schnellnavigation
├── README_de.md                   # Deutsche Dokumentation mit 18-Punkte-Schnellnavigation
├── SECURITY.md                    # Sicherheitsrichtlinie mit 48h-Reaktions- und 5-Tage-Triage-SLA
├── SKILL.md                       # Eigenständiger Dual-Use-Produkt-Skill (Policy P-022)
├── THIRD_PARTY_LICENSES.md        # Level 1 SBOM und reines Stdlib-Abhängigkeitsinventar
├── THIRD_PARTY_LICENSES.txt       # Kanonische Level 1 SBOM Text-Begleitdatei
├── TODO.md                        # Aufgabenverwaltung mit STATUS-Tabelle und Release-Gates
├── ellmos-module.v2.json          # Modulmanifest für den ellmos-Katalog
├── llm.txt                        # Kompatibilitätsverweis auf llms.txt und SKILL.md
├── llms.txt                       # Maschinenlesbares LLM-Kontextdokument
└── pyproject.toml                 # PEP 621 Paket-Metadaten und Konfiguration
```

---

<a id="sec-16"></a><a id="entwicklung--testmatrix"></a>
## Entwicklung & Testmatrix

```bash
pytest -ra -v
python -m ruff check src tests
python -m compileall -q src tests
```

---

<a id="sec-17"></a><a id="sicherheitsrichtlinie--kontakt"></a>
## Sicherheitsrichtlinie & Kontakt

Sicherheit und Datenschutz haben oberste Priorität:

- **Reaktionszeit (SLA):** Erste Rückmeldung auf Sicherheitsmeldungen innerhalb von **48 Stunden**.
- **Triage-Garantie:** Bestätigung des Triage- und Behebungsplans innerhalb von **5 Werktagen**.
- **Sicherheitskontakte:**
  - `security@open-bricks.org`
  - `security@ellmos.ai`
  - `support@lukasgeiger.com`
  - `lukas@open-bricks.org`
- **Vertrauliche Meldung:** Einreichung über [GitHub Security Advisories](https://github.com/ellmos-ai/accounts-core/security/advisories/new).

---

<a id="sec-18"></a><a id="gesetzlicher-hinweis--haftungsbeschraenkung"></a>
## Gesetzlicher Hinweis & Haftungsbeschränkung

Diese Software wird unentgeltlich unter der MIT-Lizenz als Open-Source-Software bereitgestellt. Gemäß den gesetzlichen Bestimmungen des deutschen Schenkungs- und Gefälligkeitsrechts (§ 521 BGB) ist die Haftung bei unentgeltlicher Überlassung auf Vorsatz und grobe Fahrlässigkeit beschränkt. Insbesondere wird keine Gewährleistung für die Eignung für einen bestimmten Zweck oder die Mängelfreiheit übernommen.

*Idee & Abnahme: Geiger · Textassistenz: LLM-gestützt · Grafik: SVG-generiert*
