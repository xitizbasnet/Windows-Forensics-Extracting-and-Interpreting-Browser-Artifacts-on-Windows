# Windows-Forensics-Extracting-and-Interpreting-Browser-Artifacts-on-Windows
Windows-Forensics-Extracting and Interpreting Browser Artifacts on Windows

## Introduction

Web browsers retain rich forensic evidence—browsing history, cookies, cached resources, download records, and credential stores—that helps investigators reconstruct user activity and initial-access timelines. This lab covers extracting and inspecting browser artifacts from Windows profiles using a mix of GUI viewers and SQLite inspection while clarifying native capabilities versus decryption/parsing limits.

## Project Objectives and Learning Outcomes

* Locate Chromium/Edge and Firefox profile directories on Windows.
* Inspect browsing history and understand cache storage formats (noting that BrowserHistoryViewer/Foxton tools do not natively parse raw Chromium `Cache` folders out of the box).
* Query SQLite browser databases (`History`, `Cookies`/`Network\Cookies`) safely using read-only copies.
* Understand DPAPI encryption limits for stored passwords and handle credentials securely during investigations.

## Project Architecture

Browser analysis should operate on **copied profile artifacts** inside an isolated lab directory rather than live locked browser files. Analysts inspect SQLite tables and exported reports to build timelines without altering active sessions.

## Architecture Diagram

```mermaid
flowchart LR
    A[Target Windows Profile / Disk Image] -->|Copy Locked Files Safely| B[Isolated Case Workspace]
    B --> C[History Viewer / Timeline Tools]
    B --> D[DB Browser for SQLite - History & Cookies]
    B --> E[Credential Audit - DPAPI Context Only]
    C --> F[Case Notes & Timeline Correlation]
    D --> F
    E --> F

```

## Lab Environment and Prerequisites

* **Workstation:** Windows 10/11 or Windows Server VM (VirtualBox/VMware) with Administrator privileges.
* **Target Data:** Copied browser profile directories or mounted disk image artifacts from a lab test account.
* **Baseline Skills:** Windows file paths, SQLite table browsing, and basic DFIR chain-of-custody habits.

## Tools and Technologies

* **DB Browser for SQLite (`DB.Browser.for.SQLite.exe`):** Desktop SQLite editor for inspecting `History` and `Cookies` tables (open copies in read-only mode).
* **NirSoft BrowsingHistoryView / WebBrowserPassView:** Utility suite for history review and credential audits (note: endpoint AV/EDR often flags password-recovery utilities; run only in authorized labs).
* **Foxton Browser History Viewer:** Commercial/trial history-focused viewer (verify supported browser schemas and cache-import features in your exact build).

## Installation and Configuration

Perform installations on the **analyst workstation** after isolating test profiles.

1. **DB Browser for SQLite:** Install from the official project release and verify it opens `.sqlite` / extensionless SQLite files.
2. **NirSoft Utilities:** Extract to `C:\Tools\NirSoft\` and add exclusions only within an approved lab VM.
3. **Foxton Browser History Viewer:** Install per vendor documentation if licensed for your lab.

```powershell
# PowerShell (Analyst Workstation) - copy target Chromium profile artifacts safely
$Src = "C:\Users\LabUser\AppData\Local\Google\Chrome\User Data\Default"
$Dst = "D:\Cases\Case04\chrome_default"
New-Item -ItemType Directory -Path $Dst -Force | Out-Null
Copy-Item "$Src\History", "$Src\Network\Cookies" -Destination $Dst -ErrorAction SilentlyContinue
Get-ChildItem $Dst | Select-Object Name, Length, LastWriteTimeUtc

```

## Step-by-Step Practical Exercises

### Exercise 1: Extracting Browser History

**Objective:** Review visited URLs, titles, and visit timestamps across installed browsers.

**Steps:**

1. Close the target browser or work from the copied profile folder in `D:\Cases\Case04\`.
2. Open your history viewer (or load the copied `History` database in DB Browser for SQLite).
3. Filter by date/time range and export results for timeline review.

**Configuration / Commands:**

```sql
-- SQLite (DB Browser for SQLite - Execute SQL tab on copied History DB)
SELECT datetime(last_visit_time/1000000 - 11644473600, 'unixepoch', 'localtime') AS last_visit_local,
       url, title, visit_count
FROM urls
ORDER BY last_visit_time DESC
LIMIT 50;

```

**Expected Output:** Chronological list of visited URLs, page titles, visit counts, and local timestamps.

**Validation:** Confirm timestamps convert cleanly from WebKit/LDAP epoch microseconds and match known test browsing.

### Exercise 2: Recovering Stored Passwords (Authorized Audit Scope)

**Objective:** Assess stored credential exposure while respecting DPAPI encryption and AV/EDR boundaries.

**Steps:**

1. Confirm written authorization and isolate the lab VM.
2. Run `WebBrowserPassView.exe` only if permitted by lab policy; note that modern Chromium/Edge encrypts secrets with DPAPI (and app-bound protections on newer builds), so offline copies from another machine will not decrypt automatically without matching user/DPAPI context.
3. Export only sanitized summary metadata (domains/counts) rather than plaintext passwords.

**Configuration / Commands:**

```powershell
# PowerShell (Lab Workstation) - check presence of Login Data without dumping secrets
Test-Path "D:\Cases\Case04\chrome_default\Login Data"

```

**Expected Output:** Audit confirmation of whether credential stores exist and whether decryption succeeded under the current user context.

**Validation:** Verify no plaintext passwords or exported credential CSVs remain in shared folders or Git staging areas.

### Exercise 3: Analyzing Browser Cookies

**Objective:** Inspect cookie domains, names, creation/expiry dates, and security flags.

**Steps:**

1. Locate the SQLite cookie database (`Network\Cookies` in modern Chrome/Edge profiles; legacy `Cookies` in older builds).
2. Open the copied file in **DB Browser for SQLite**.
3. Query `cookies` (and `encrypted_values` / flags) to identify session or tracking domains.

**Configuration / Commands:**

```sql
-- SQLite (DB Browser for SQLite)
SELECT host_key, name, path, is_secure, is_httponly,
       datetime(creation_utc/1000000 - 11644473600, 'unixepoch', 'localtime') AS created_local,
       datetime(expires_utc/1000000 - 11644473600, 'unixepoch', 'localtime') AS expires_local
FROM cookies
ORDER BY creation_utc DESC
LIMIT 50;

```

**Expected Output:** Tabular cookie records showing host keys, names, flags, and converted timestamps.

**Validation:** Confirm `host_key` entries match expected sites and flag unusual third-party or short-lived auth cookies.

### Exercise 4: Examining Browser Cache

**Objective:** Identify cached web resources and verify whether your viewer supports raw cache formats.

**Steps:**

1. Locate `Cache\Cache_Data` (Chromium/Edge) or `cache2` (Firefox) in the copied profile.
2. Check your tool's documentation: do **not** assume Foxton Browser History Viewer natively parses raw Chromium `Cache_Data` via `File > Load Cache` without a supported plugin/importer.
3. Pair cache file metadata with `History` and network/proxy logs to confirm what was actually fetched.

**Configuration / Commands:**

```powershell
# PowerShell (Analyst Workstation) - enumerate cached files and sizes
Get-ChildItem "C:\Users\LabUser\AppData\Local\Google\Chrome\User Data\Default\Cache\Cache_Data" -ErrorAction SilentlyContinue |
  Measure-Object -Property Length -Sum -Average

```

**Expected Output:** File counts, total byte volume, and write timestamps for cached entries.

**Validation:** Cross-check notable timestamps against Exercise 1 `urls` records.

### Exercise 5: Interpreting Download Records

**Objective:** Reconstruct downloaded files, source URLs, destination paths, and completion status.

**Steps:**

1. Open the copied `History` SQLite database in **DB Browser for SQLite**.
2. Inspect `downloads` and `downloads_url_chains` to trace redirect chains and final filenames.
3. Flag executables, archives, or scripts saved to `Downloads` or temporary folders.

**Configuration / Commands:**

```sql
-- SQLite (DB Browser for SQLite)
SELECT d.id, d.tab_url, c.url AS final_url, d.target_path, d.received_bytes, d.state
FROM downloads d
LEFT JOIN downloads_url_chains c ON d.id = c.id
ORDER BY d.start_time DESC;

```

**Expected Output:** Download rows mapping initial/final URLs, local target paths, byte sizes, and states.

**Validation:** Verify hashes of any retained sample files separately before malware triage.

## Configuration Examples and Commands

| Artifact | Primary Location (Chrome/Edge) | Inspection Method |
| --- | --- | --- |
| History & Downloads | `User Data\Default\History` | SQLite `urls`, `downloads`, `downloads_url_chains` |
| Cookies | `User Data\Default\Network\Cookies` | SQLite `cookies` (read-only copy) |
| Cache | `User Data\Default\Cache\Cache_Data` | Metadata listing + dedicated cache/DFIR parsers |

## Dashboard and Monitoring Examples

Browser artifacts are collected on demand or during triage rather than streamed continuously. Export sanitized SQLite query outputs (CSV/JSON) into SIEM/SOAR case records keyed by `Host`, `Profile`, and `SHA256`.

## Alerting and Notification Configuration

Raise high-priority analyst alerts for downloads of unsigned scripts/executables, unexpected credential-store access, or anomalous domains correlated with endpoint alerts—never attach raw credential exports to tickets.

## Troubleshooting Guide

| Symptom | Likely Cause | Resolution |
| --- | --- | --- |
| SQLite open fails / `database is locked` | Browser actively holding lock or WAL/journal missing | Copy `History`/`Cookies` (plus `-wal`/`-shm` if present) to a case folder first |
| `cookies` table missing in `Default` | Newer Chromium path layout | Check `Network\Cookies` instead of `Default\Cookies` |
| Cache import fails in viewer | Native format mismatch | Verify tool version/plugin support; rely on SQLite `History` and DFIR cache parsers |
| Password viewer blocked | EDR/AV policy | Run only in authorized isolated lab VMs; prefer metadata audits in production |

## Security Best Practices

* **Evidence integrity:** Hash copied SQLite files (SHA-256) before opening them.
* **Least privilege & isolation:** Keep password-recovery tools out of production gold images and segmented corporate networks.
* **Secret hygiene:** Never commit recovered passwords, session cookies, or raw user profiles to Git.
* **Patching & hygiene:** Keep browsers, OS builds, and forensic utilities updated.

## Learning Outcomes

Analysts can safely extract browser SQLite artifacts, convert WebKit timestamps, recognize modern Chromium path and encryption nuances, and correlate downloads with browsing history.

## Official Documentation and References

* SQLite Database Browser (DB Browser for SQLite): [https://sqlitebrowser.org/](https://sqlitebrowser.org/)
* NirSoft WebBrowserPassView: [https://www.nirsoft.net/utils/web_browser_password.html](https://www.nirsoft.net/utils/web_browser_password.html)
* Chromium Source / Profile Storage Notes: [https://chromium.googlesource.com/chromium/src/+/main/docs/user_profile.md](https://www.google.com/search?q=https://chromium.googlesource.com/chromium/src/%2B/main/docs/user_profile.md)

## Conclusion

Combining read-only SQLite queries with disciplined profile copying produces reliable browser timelines while avoiding locked-file corruption and credential exposure.

## Summary of Technical Corrections

* **Cookie path & locks:** Updated references to account for `Network\Cookies` in modern Chromium profiles and copying files before SQLite inspection.
* **Cache & password caveats:** Flagged that raw Chromium cache parsing is not guaranteed by generic history viewers and noted DPAPI/encryption constraints on offline password recovery.
* **Portfolio preference:** Omitted **Recommended GitHub Folder Structure** per your instruction.
