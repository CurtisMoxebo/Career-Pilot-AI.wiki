# Windows Server 2022 Deployment Runbook

This runbook documents the production hosting setup for **CareerPilot AI** on a **local Windows Server 2022 home server** behind **IIS** with automated **GitHub Actions CI/CD**.

---

## 1. Server Directory Layout

Keep application binaries, static frontend files, private resume uploads, and rotating logs cleanly separated on disk:

```text
C:\CareerPilotAI\
├── web\                 # Compiled React static files (IIS site root)
├── api\                 # Built Node.js + Express + Prisma API
├── private-uploads\     # Uploaded user resumes (STRICTLY OUTSIDE IIS web root)
├── logs\                # Daily rotating JSON logs (ILogger)
└── backups\             # Automated daily MariaDB SQL dumps
```

> **Security Rule:** `C:\CareerPilotAI\private-uploads\` must **never** be mapped as an IIS virtual directory or placed inside `C:\CareerPilotAI\web\`. Grant NTFS read/write access only to the Node.js API service account.

---

## 2. IIS Reverse Proxy Setup (`URL Rewrite` + `ARR`)

1. Install the **IIS** role via Server Manager.
2. Install **IIS URL Rewrite 2.1** and **Application Request Routing (ARR) 3.0**.
3. In IIS Manager → Server Node → **Application Request Routing Cache** → **Server Proxy Settings** → check **Enable proxy**.
4. Create an IIS site pointing to `C:\CareerPilotAI\web\` and place the following `web.config` in the root:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <system.webServer>
    <rewrite>
      <rules>
        <!-- Proxy /api/* requests to local Node.js Express API -->
        <rule name="ReverseProxyAPI" stopProcessing="true">
          <match url="^api/(.*)" />
          <action type="Rewrite" url="http://127.0.0.1:4000/api/{R:1}" />
        </rule>

        <!-- SPA fallback for React Router routes -->
        <rule name="ReactRouterFallback" stopProcessing="true">
          <match url=".*" />
          <conditions logicalGrouping="MatchAll">
            <add input="{REQUEST_FILENAME}" matchType="IsFile" negate="true" />
            <add input="{REQUEST_FILENAME}" matchType="IsDirectory" negate="true" />
          </conditions>
          <action type="Rewrite" url="/index.html" />
        </rule>
      </rules>
    </rewrite>
  </system.webServer>
</configuration>
```

---

## 3. HTTPS / TLS & Firewall Hardening

- **HTTPS Certificate:** Use **win-acme (WACS)** to provision and auto-renew a free Let's Encrypt TLS certificate bound directly to the IIS site (`443`), with HTTP (`80`) redirecting to HTTPS.
- **Windows Defender Firewall & Router Port Forwarding:**
  - Expose **only TCP `443`** (and `80` solely for HTTP→HTTPS redirect / ACME challenge if using HTTP-01 validation).
  - Keep **MariaDB (`3306`)**, **Node.js API (`4000`)**, **RDP (`3389`)**, and **WinRM/SSH** strictly closed to the public internet.

---

## 4. Running the Node.js API as a Service

Run the Express API (`127.0.0.1:4000`) as a managed Windows Service using **NSSM** (Non-Sucking Service Manager) or **PM2 Windows Service** so it auto-starts on reboot and restarts cleanly on failure:
- Service name: `CareerPilotAI-API`
- Working directory: `C:\CareerPilotAI\api`
- Environment secrets stored securely on the server (never committed to Git).

---

## 5. Automated CI/CD with Self-Hosted GitHub Actions Runner

Using a **self-hosted GitHub Actions runner** installed as a Windows Service on Windows Server 2022 lets deployments happen automatically over outbound HTTPS—zero inbound admin ports required.

1. In GitHub repo → **Settings → Actions → Runners → New self-hosted runner (Windows)**.
2. Install on Windows Server 2022 under a dedicated least-privilege service account and configure it to run as a Windows Service with label `windows-home-server`.
3. **CI/CD Flow on Push / Merge to `main`:**
   - **Job 1 (`ci` on `ubuntu-latest`):** `npm ci` → lint → typecheck → Vitest unit/service/AI-contract/frontend tests → Vitest MariaDB integration tests → build `web` & `api` → upload release artifact.
   - **Job 2 (`deploy` on `[self-hosted, windows-home-server]`):** Download release artifact → deploy `api` → run `npx prisma migrate deploy` → swap `C:\CareerPilotAI\web\` → restart `CareerPilotAI-API` Windows Service → verify `GET http://127.0.0.1:4000/api/health`.

---

## 6. Automated MariaDB Backups & Log Rotation

- **Database Backups:** Schedule a daily **Windows Task Scheduler** PowerShell job running `mariadb-dump` into `C:\CareerPilotAI\backups\` (compressed `.sql.gz`, retaining the last 14–30 days, optionally synced to encrypted off-site storage).
- **Log Rotation:** `ILogger` writes daily rotating JSON logs into `C:\CareerPilotAI\logs\` with max file size and retention policy (e.g., 30 days) and automatic PII/secret redaction.
