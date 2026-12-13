# QuIntake setup scripts

These scripts create a secure deployment foundation and explain every action while they run. They are intended for an organization’s technical operator or implementation partner.

They automate prerequisite checks, organization configuration, random secret generation, private deployment directories, Postgres/Redis/object-storage Compose configuration, secret-file protection, a launch manifest, and optional infrastructure startup.

They do not silently decide legal policy, retention, eligibility, conflicts, jurisdiction, capacity, professional responsibility, or production approval. They also do not pretend that containers alone are a production legal-intake service.

## Windows PowerShell

From the repository root:

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\scripts\setup-quintake.ps1
```

To start only the infrastructure services:

```powershell
.\scripts\setup-quintake.ps1 -ProvisionInfrastructure
```

To choose a target directory:

```powershell
.\scripts\setup-quintake.ps1 -TargetDirectory C:\QuIntake\production
```

## macOS/Linux

From the repository root:

```bash
chmod +x scripts/setup-quintake.sh
./scripts/setup-quintake.sh
```

To start only the infrastructure services:

```bash
./scripts/setup-quintake.sh --provision-infrastructure
```

To choose a target directory:

```bash
./scripts/setup-quintake.sh --target /srv/quintake-production
```

## What it creates

- `.env.production`: private credentials and organization configuration; never commit it;
- `docker-compose.yml`: private Postgres, Redis, object-storage, and opt-in API services;
- `config/deployment-manifest.json`: required components and human launch gates;
- `secrets/`, `exports/`, `backups/`, `logs/`, and `documents-quarantine/`;
- `NEXT-STEPS.txt`: a plain-language handoff.

## Why the API is opt-in

The repository does not silently pull an unknown application image or generate a fake production backend. Set `QUINTAKE_API_IMAGE` only to an application build approved by the deploying organization’s designated technical, security/privacy, records, accessibility, and legal/professional-responsibility owners. Where required by that organization, include an independent security assessment, hosting-provider review, or external compliance review. The QuIntake project does not grant production approval.

The scripts are deliberately verbose so an operator can understand what is happening, why it is happening, and where to stop for review.
