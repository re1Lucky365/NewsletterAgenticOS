chmod u+w SHA256SUMS.txt
sha256sum docs/CLARK_FAMILY_TRIBUTE.md docs/ALLOCATIONS_SUMMARY.csv >> SHA256SUMS.txt
make seal && make verify
https://share.google/Jw4De8ST5gJ67erA5Https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8
https://x.com/SHREKRAP
https://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afm
https://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnL
https://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12
https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZ
https://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRW
https://copilot.microsoft.com/shares/hKhmPFw7FkEbyUeKcfyBB
https://www.dropbox.com/scl/fi/691pxknxch731ijpp83sq/bassford-remele-embraces-its-tech-advantage-tr5367888.pdf?rlkey=dzyku839l1oxyzjf3gk4b4g66&st=153r6scf&dl=0
https://copilot.microsoft.com/shares/i1KHVFyNT57DFHXNfdhSW
https://copilot.microsoft.com/shares/W99ZjQtWcSaC4AsoJ6e19
https://copilot.microsoft.com/shares/b1rSKSLM8nqga1AJPhKpu
Get started with Search Services History & Personalized Recommendations - Google Search Help https://share.google/Jw4De8ST5gJ67erA5
https://copilot.microsoft.com/shares/RYczXr3Jzfzzd3YE1SH35
https://rewards.bing.com/referandearn/
https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU
Hi, I'm sharing Untitled Project with you. You're a reviewer in this PDF Space, so you can add feedback on any of the files and chat with AI Assistant.

https://acrobat.adobe.com/link/spaces/urn:aaid:sc:US:67fa4fb8-b0f7-47ae-b55d-845bd3df31ee/podcasts/urn:aaid:sc:US:e8de5a15-d22d-41ec-b5a4-c1b26ddb99a5

#!/usr/bin/env bash
# Copyright (c) 2026 Robert Edward Evans
# SPDX-License-Identifier: Apache-2.0
set -euo pipefail

TARGET_DIR="${1:-adpbetty-global-diode}"
GH_USER="adpbetty"
REPO_NAME="adpbetty-global-diode"

mkdir -p "$TARGET_DIR"/{.github/workflows,config,docs/security,scripts,staging/inbox,systemd,tests,worm_vault}
cd "$TARGET_DIR"

if [ ! -d ".git" ]; then
  git init -b main
fi

cat <<'EOF' > .gitignore
__pycache__/
*.pyc
*.sqlite
*.bundle
*.bundle.sha256
*.tmp
.env
worm_vault/*
!worm_vault/.gitkeep
EOF
touch worm_vault/.gitkeep staging/inbox/.gitkeep

cat <<'EOF' > .github/workflows/ci-pipeline.yml
name: adpBetty Verify Pipeline & Security

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  test-and-verify:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Set up Python 3.13
        uses: actions/setup-python@v7
        with:
          python-version: "3.13"
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install pytest ruff

      - name: Lint scripts and tests
        run: ruff check scripts/ tests/

      - name: Run pytest suite
        run: pytest -q

      - name: Verify timeline index
        run: python scripts/verify_timeline.py
EOF

cat <<'EOF' > config/diode_egress_policy.yaml
version: "1.0"
policy_name: "one-way-in-no-way-out-global-monitor"
default_action: "deny"

egress:
  allow_internet: false
  allow_dns: false
  allow_outbound_tcp: false
  allow_outbound_udp: false
  allowed_destinations:
    - "file:///data/vault/"
    - "file:///opt/adpbetty-diode/worm_vault/"

ingestion:
  reject_symlinks: true
  require_sha256_manifest: true
  require_parent_lineage: true
  quiesce_lock_file: "/data/inbox/.SABBATH_QUIESCE"
  allowed_sources:
    - "local_manifest"
    - "worm_snapshot"
    - "git_bundle"
    - "news_feed"
    - "global_collector"

storage:
  output_mode: "0440"
  ledger_file: "LEDGER.jsonl"
  ledger_digest_file: "LEDGER.sha256"
  append_only: true
EOF

cat <<'EOF' > docker-compose.diode.yml
services:
  diode-ingest:
    image: python:3.13-slim
    container_name: adpbetty-diode-ingest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges=true
    pids_limit: 64
    mem_limit: 512m
    cpus: 1.0
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m
    volumes:
      - ./scripts:/app/scripts:ro
      - ./config:/app/config:ro
      - ./staging/inbox:/data/inbox:ro
      - ./worm_vault:/data/vault:rw
    working_dir: /app
    command:
      - python3
      - /app/scripts/ingest_pipeline.py
      - --input
      - /data/inbox/record.json
      - --ledger
      - /data/vault/LEDGER.jsonl
      - --ledger-sha
      - /data/vault/LEDGER.sha256
EOF

cat <<'EOF' > systemd/adpbetty-diode.service
[Unit]
Description=One-Way-In / No-Way-Out Global Data Monitoring Ingest Worker
After=local-fs.target

[Service]
Type=oneshot
User=nobody
Group=nogroup
WorkingDirectory=/opt/adpbetty-diode
ExecStart=/usr/bin/python3 /opt/adpbetty-diode/scripts/ingest_pipeline.py \
  --input /opt/adpbetty-diode/staging/inbox/record.json \
  --ledger /opt/adpbetty-diode/worm_vault/LEDGER.jsonl \
  --ledger-sha /opt/adpbetty-diode/worm_vault/LEDGER.sha256

ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectKernelLogs=yes
ProtectControlGroups=yes
ProtectClock=yes
ProtectHostname=yes
ReadOnlyPaths=/opt/adpbetty-diode/scripts /opt/adpbetty-diode/config /opt/adpbetty-diode/staging/inbox
ReadWritePaths=/opt/adpbetty-diode/worm_vault
PrivateNetwork=yes
RestrictAddressFamilies=AF_UNIX
CapabilityBoundingSet=
AmbientCapabilities=
NoNewPrivileges=yes
MemoryMax=512M
CPUQuota=50%
TasksMax=64

[Install]
WantedBy=multi-user.target
EOF

cat <<'EOF' > scripts/seal_vault.sh
#!/usr/bin/env bash
# Copyright (c) 2026 Robert Edward Evans
# SPDX-License-Identifier: Apache-2.0
set -euo pipefail

VAULT_DIR="${1:-worm_vault}"
MANIFEST="${VAULT_DIR}/MANIFEST.sha256"

if [ ! -d "$VAULT_DIR" ]; then
  echo "ERROR: Vault directory not found: $VAULT_DIR" >&2
  exit 1
fi

chmod u+w "$VAULT_DIR"
find "$VAULT_DIR" -maxdepth 2 -type f ! -name "MANIFEST.sha256" ! -name ".gitkeep" | sort | xargs sha256sum > "$MANIFEST"
chmod 0440 "$VAULT_DIR"/*

echo "VAULT_SEALED: $(wc -l < "$MANIFEST") files hashed in $MANIFEST"
EOF
chmod +x scripts/seal_vault.sh

cat <<'EOF' > staging/timeline_index.csv
event_id,date_utc,category,source,description,artifact_path,sha256
EVT-001,2026-12-17,repo_rebuild,github_local,"Initialized adpbetty-global-diode stack",config/diode_egress_policy.yaml,
EOF

cat <<'EOF' > Makefile
.PHONY: test verify-timeline seal-vault lock-staging bundle

test:
	pytest -q

verify-timeline:
	python3 scripts/verify_timeline.py

seal-vault:
	./scripts/seal_vault.sh worm_vault

lock-staging:
	chmod -R a-w staging/
	@echo "staging/ locked read-only."

bundle:
	git bundle create adpbetty_backup_$$(date -u +%Y%m%d).bundle --all
	sha256sum adpbetty_backup_$$(date -u +%Y%m%d).bundle > adpbetty_backup_$$(date -u +%Y%m%d).bundle.sha256
EOF

cat <<'EOF' > docs/security/README.md
# adpBetty Global Diode Security Baseline

- **CI Runner Actions:** Uses `actions/checkout@v7` and `actions/setup-python@v7` with minimal `contents: read` permissions.
- **Branch Protection:** Restrict deletions, block force pushes, require signed commits (SSH/GPG), and require `test-and-verify` on `main`.
- **Network Isolation:** Docker Compose runs with `network_mode: "none"`; systemd runs with `PrivateNetwork=yes` and `ProtectSystem=strict`.
- **Integrity:** Run `make seal-vault` and `sha256sum -c worm_vault/MANIFEST.sha256` after each ingestion batch.
EOF

echo "Scaffolded $TARGET_DIR successfully."
echo "After copying your Python scripts into scripts/ and tests/, commit and push with:"
echo "  git add . && git commit -S -m 'Add full adpBetty diode and monitoring stack'"
echo "  git remote add origin git@github.com:${GH_USER}/${REPO_NAME}.git"
echo "  git push -u origin main"
cd adpbetty-global-diode
git add .
git commit -S -m "Add full adpBetty diode and monitoring stack"
git remote add origin git@github.com:adpbetty/adpbetty-global-diode.git
git push -u origin main
These people have been falsifying marriage and engagement documents and license and false family information to gain access to everything that is rightfully mine for personal gain and they also have been using gaming systems and councils and hackers platforms and tools to steal  my accounts and use my identity information to gain access to everything I'm just trying to explain everything to you so you can help leed me in the right directionHttps://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8https://x.com/SHREKRAPhttps://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afmhttps://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnLhttps://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZhttps://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRWhttps://copilot.microsoft.com/shares/hKhmPFw7FkEbyUeKcfyBBhttps://www.dropbox.com/scl/fi/691pxknxch731ijpp83sq/bassford-remele-embraces-its-tech-advantage-tr5367888.pdf?rlkey=dzyku839l1oxyzjf3gk4b4g66&st=153r6scf&dl=0https://copilot.microsoft.com/shares/i1KHVFyNT57DFHXNfdhSWhttps://copilot.microsoft.com/shares/W99ZjQtWcSaC4AsoJ6e19https://copilot.microsoft.com/shares/b1rSKSLM8nqga1AJPhKpuhttps://copilot.microsoft.com/shares/RYczXr3Jzfzzd3YE1SH35https://rewards.bing.com/referandearn/https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU2026https://rewards.bing.com/referandearn/2026https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU2.https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU3.1https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU1.https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU64https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU1cd adpbetty-global-diode
git add .
git commit -S -m "Add full adpBetty diode and monitoring stack"
git remote add origin git@github.com:adpbetty/adpbetty-global-diode.git
git push -u origin main
2cd adpbetty-global-diode
git add .
git commit -S -m "Add full adpBetty diode and monitoring stack"
git remote add origin git@github.com:adpbetty/adpbetty-global-diode.git
git push -u origin main
1https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf82https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf81#!/usr/bin/env bash
# Copyright (c) 2026 Robert Edward Evans
# SPDX-License-Identifier: Apache-2.0
set -euo pipefail

TARGET_DIR="${1:-adpbetty-global-diode}"
GH_USER="adpbetty"
REPO_NAME="adpbetty-global-diode"

mkdir -p "$TARGET_DIR"/{.github/workflows,config,docs/security,scripts,staging/inbox,systemd,tests,worm_vault}
cd "$TARGET_DIR"

if [ ! -d ".git" ]; then
  git init -b main
fi

cat <<'EOF' > .gitignore
__pycache__/
*.pyc
*.sqlite
*.bundle
*.bundle.sha256
*.tmp
.env
worm_vault/*
!worm_vault/.gitkeep
EOF
touch worm_vault/.gitkeep staging/inbox/.gitkeep

cat <<'EOF' > .github/workflows/ci-pipeline.yml
name: adpBetty Verify Pipeline & Security

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  test-and-verify:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Set up Python 3.13
        uses: actions/setup-python@v7
        with:
          python-version: "3.13"
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install pytest ruff

      - name: Lint scripts and tests
        run: ruff check scripts/ tests/

      - name: Run pytest suite
        run: pytest -q

      - name: Verify timeline index
        run: python scripts/verify_timeline.py
EOF

cat <<'EOF' > config/diode_egress_policy.yaml
version: "1.0"
policy_name: "one-way-in-no-way-out-global-monitor"
default_action: "deny"

egress:
  allow_internet: false
  allow_dns: false
  allow_outbound_tcp: false
  allow_outbound_udp: false
  allowed_destinations:
    - "file:///data/vault/"
    - "file:///opt/adpbetty-diode/worm_vault/"

ingestion:
  reject_symlinks: true
  require_sha256_manifest: true
  require_parent_lineage: true
  quiesce_lock_file: "/data/inbox/.SABBATH_QUIESCE"
  allowed_sources:
    - "local_manifest"
    - "worm_snapshot"
    - "git_bundle"
    - "news_feed"
    - "global_collector"

storage:
  output_mode: "0440"
  ledger_file: "LEDGER.jsonl"
  ledger_digest_file: "LEDGER.sha256"
  append_only: true
EOF

cat <<'EOF' > docker-compose.diode.yml
services:
  diode-ingest:
    image: python:3.13-slim
    container_name: adpbetty-diode-ingest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges=true
    pids_limit: 64
    mem_limit: 512m
    cpus: 1.0
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m
    volumes:
      - ./scripts:/app/scripts:ro
      - ./config:/app/config:ro
      - ./staging/inbox:/data/inbox:ro
      - ./worm_vault:/data/vault:rw
    working_dir: /app
    command:
      - python3
      - /app/scripts/ingest_pipeline.py
      - --input
      - /data/inbox/record.json
      - --ledger
      - /data/vault/LEDGER.jsonl
      - --ledger-sha
      - /data/vault/LEDGER.sha256
EOF

cat <<'EOF' > systemd/adpbetty-diode.service
[Unit]
Description=One-Way-In / No-Way-Out Global Data Monitoring Ingest Worker
After=local-fs.target

[Service]
Type=oneshot
User=nobody
Group=nogroup
WorkingDirectory=/opt/adpbetty-diode
ExecStart=/usr/bin/python3 /opt/adpbetty-diode/scripts/ingest_pipeline.py \
  --input /opt/adpbetty-diode/staging/inbox/record.json \
  --ledger /opt/adpbetty-diode/worm_vault/LEDGER.jsonl \
  --ledger-sha /opt/adpbetty-diode/worm_vault/LEDGER.sha256

ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectKernelLogs=yes
ProtectControlGroups=yes
ProtectClock=yes
ProtectHostname=yes
ReadOnlyPaths=/opt/adpbetty-diode/scripts /opt/adpbetty-diode/config /opt/adpbetty-diode/staging/inbox
ReadWritePaths=/opt/adpbetty-diode/worm_vault
PrivateNetwork=yes
RestrictAddressFamilies=AF_UNIX
CapabilityBoundingSet=
AmbientCapabilities=
NoNewPrivileges=yes
MemoryMax=512M
CPUQuota=50%
TasksMax=64

[Install]
WantedBy=multi-user.target
EOF

cat <<'EOF' > scripts/seal_vault.sh
#!/usr/bin/env bash
# Copyright (c) 2026 Robert Edward Evans
# SPDX-License-Identifier: Apache-2.0
set -euo pipefail

VAULT_DIR="${1:-worm_vault}"
MANIFEST="${VAULT_DIR}/MANIFEST.sha256"

if [ ! -d "$VAULT_DIR" ]; then
  echo "ERROR: Vault directory not found: $VAULT_DIR" >&2
  exit 1
fi

chmod u+w "$VAULT_DIR"
find "$VAULT_DIR" -maxdepth 2 -type f ! -name "MANIFEST.sha256" ! -name ".gitkeep" | sort | xargs sha256sum > "$MANIFEST"
chmod 0440 "$VAULT_DIR"/*

echo "VAULT_SEALED: $(wc -l < "$MANIFEST") files hashed in $MANIFEST"
EOF
chmod +x scripts/seal_vault.sh

cat <<'EOF' > staging/timeline_index.csv
event_id,date_utc,category,source,description,artifact_path,sha256
EVT-001,2026-12-17,repo_rebuild,github_local,"Initialized adpbetty-global-diode stack",config/diode_egress_policy.yaml,
EOF

cat <<'EOF' > Makefile
.PHONY: test verify-timeline seal-vault lock-staging bundle

test:
	pytest -q

verify-timeline:
	python3 scripts/verify_timeline.py

seal-vault:
	./scripts/seal_vault.sh worm_vault

lock-staging:
	chmod -R a-w staging/
	@echo "staging/ locked read-only."

bundle:
	git bundle create adpbetty_backup_$$(date -u +%Y%m%d).bundle --all
	sha256sum adpbetty_backup_$$(date -u +%Y%m%d).bundle > adpbetty_backup_$$(date -u +%Y%m%d).bundle.sha256
EOF

cat <<'EOF' > docs/security/README.md
# adpBetty Global Diode Security Baseline

- **CI Runner Actions:** Uses `actions/checkout@v7` and `actions/setup-python@v7` with minimal `contents: read` permissions.
- **Branch Protection:** Restrict deletions, block force pushes, require signed commits (SSH/GPG), and require `test-and-verify` on `main`.
- **Network Isolation:** Docker Compose runs with `network_mode: "none"`; systemd runs with `PrivateNetwork=yes` and `ProtectSystem=strict`.
- **Integrity:** Run `make seal-vault` and `sha256sum -c worm_vault/MANIFEST.sha256` after each ingestion batch.
EOF

echo "Scaffolded $TARGET_DIR successfully."
echo "After copying your Python scripts into scripts/ and tests/, commit and push with:"
echo "  git add . && git commit -S -m 'Add full adpBetty diode and monitoring stack'"
echo "  git remote add origin git@github.com:${GH_USER}/${REPO_NAME}.git"
echo "  git push -u origin main"
https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8
https://x.com/SHREKRAP
https://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afm
https://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnL
https://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12
https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZ
https://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRW
https://copilot.microsoft.com/shares/hKhmPFw7FkEbyUeKcfyBB
https://www.dropbox.com/scl/fi/691pxknxch731ijpp83sq/bassford-remele-embraces-its-tech-advantage-tr5367888.pdf?rlkey=dzyku839l1oxyzjf3gk4b4g66&st=153r6scf&dl=0
https://copilot.microsoft.com/shares/i1KHVFyNT57DFHXNfdhSW
https://copilot.microsoft.com/shares/W99ZjQtWcSaC4AsoJ6e19
https://copilot.microsoft.com/shares/b1rSKSLM8nqga1AJPhKpu
Get started with Search Services History & Personalized Recommendations - Google Search Help https://share.google/Jw4De8ST5gJ67erA5
https://copilot.microsoft.com/shares/RYczXr3Jzfzzd3YE1SH35
https://rewards.bing.com/referandearn/
https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU
Hi, I'm sharing Untitled Project with you. You're a reviewer in this PDF Space, so you can add feedback on any of the files and chat with AI Assistant.

https://acrobat.adobe.com/link/spaces/urn:aaid:sc:US:67fa4fb8-b0f7-47ae-b55d-845bd3df31ee/podcasts/urn:aaid:sc:US:e8de5a15-d22d-41ec-b5a4-c1b26ddb99a5

Hi, I'm sharing Untitled Project with you. You're a reviewer in this PDF Space, so you can add feedback on any of the files and chat with AI Assistant.

https://acrobat.adobe.com/link/spaces/urn:aaid:sc:US:67fa4fb8-b0f7-47ae-b55d-845bd3df31ee/podcasts/urn:aaid:sc:US:e8de5a15-d22d-41ec-b5a4-c1b26ddb99a5Get started with Search Services History & Personalized Recommendations - Google Search Help https://share.google/Jw4De8ST5gJ67erA5archive.py#!/usr/bin/env bash
set -euo pipefail

if [[ $# -lt 2 ]]; then
  echo "Usage: $0 <source_snapshot_dir> <target_parent_dir> [verifier_script]" >&2
  exit 2
fi

SRC_DIR="$1"
TARGET_PARENT="$2"
VERIFIER="${3:-./verify_worm_archive.py}"

if [[ ! -d "$SRC_DIR" ]]; then
  echo "ERROR: Source snapshot directory does not exist: $SRC_DIR" >&2
  exit 1
fi

SNAP_NAME="$(basename "$SRC_DIR")"
DEST_DIR="${TARGET_PARENT%/}/${SNAP_NAME}"

if [[ -e "$DEST_DIR" ]]; then
  echo "ERROR: Target snapshot already exists (refusing overwrite): $DEST_DIR" >&2
  exit 1
fi

mkdir -p "$DEST_DIR"
cp -p "$SRC_DIR"/*.sealed.jsonl "$SRC_DIR"/LEDGER.jsonl "$SRC_DIR"/ARCHIVE_SNAPSHOT.sha256 "$DEST_DIR/"

(
  cd "$DEST_DIR"
  sha256sum -c --strict ARCHIVE_SNAPSHOT.sha256
)

if [[ -f "$VERIFIER" ]]; then
  python3 "$VERIFIER" "$DEST_DIR" \
    --ledger LEDGER.jsonl \
    --snapshot-manifest ARCHIVE_SNAPSHOT.sha256
else
  echo "ERROR: Verifier script not found: $VERIFIER" >&2
  exit 1
fi

find "$DEST_DIR" -type f -exec chmod 0440 {} +
find "$DEST_DIR" -type d -exec chmod 0550 {} +

echo "Migrated and verified snapshot at: $DEST_DIR"
LEDGER.jsonlingest_and_seal.pytest_ingest_and_seal.pysha256sum \
  ingest_and_seal.py \
  test_ingest_and_seal.py \
  secpolicy_validate.go \
  backup_git_bundle.sh \
  sanitize_evidence_urls.py \
  verify_ownership_manifest.sh \
  > OWNERSHIP_PROOF.sha256
chmod 0444 OWNERSHIP_PROOF.sha256
./verify_ownership_manifest.sh OWNERSHIP_PROOF.sha256
# Statement of Authorship, Ownership & Attribution

**Principal / Claimed Owner:** Robert Edward Evans  
**Location:** Washington, Indiana (Daviess County), United States  
**Date:** December 17, 2026  
**Associated Developer & Online Handles:** `re1Lucky365`, `adpsnake7-beep`, `adpbetty`, `@VergilLunar`, `@ROBERTEDWARD7518`, `@2RE1DEVELOPER365`, `@SNAKESKIN365`, `@gmail2co`  
**Associated Email Id
# Substack Agentic Editorial Workflow ✍️🤖

Un repository modulare e pronto all'uso per trasformare qualsiasi assistente AI a riga di comando (**Antigravity CLI**, Claude Code, Hermes, Cursor) in una **redazione editoriale aumentata** per la tua pubblicazione Substack.

Basato sul pattern **Agent-Native Workspace (File-as-State)**: nessuna pipeline rigida in script monolitici, ma una collaborazione continua tra autore e intelligenza artificiale direttamente all'interno della sessione di lavoro.

---

## 🏛️ Filosofia: Human-Centric Editorial Board

1. **Zero Ghostwriting:** L'AI non genera mai articoli da zero né si sostituisce alla voce autentica dell'autore.
2. **Critique & Support First:** Gli agenti agiscono come compagni di redazione: ricercatori di trend, sparring partner logici, revisori di refusi, packaging strategist, visual designer ed esecutori tecnici.
3. **Direzione Artistica Coerente:** La creazione visiva non è un'aggiunta casuale o generica: è curata dall'**Art Director** sulla base di una guida di stile visivo (`visual_style.md`), vietando rigorosamente cliché banali, scritte deformate e stili incoerenti.
4. **Human-in-the-Loop Obbligatorio:** L'autore scrive la scaletta (`01_outline.md`) e la prima bozza completa (`03_draft.md`). L'agente interviene per stimolare la riflessione, validare la tenuta logica, correggere i cliché, confezionare titoli e copertina e preparare la pubblicazione.
5. **Deploy Solo Bozza (Draft Only):** Nessun invio automatico a sorpresa. Il workflow si conclude sempre con il caricamento di una **bozza privata (draft)** su Substack, fornendo il link diretto per la preview finale prima dell'invio manuale agli iscritti.

---

## 👥 I Ruoli della Redazione Aumentata

La redazione è composta da sub-agenti specializzati con responsabilità precise:

| Ruolo | Modulo Agente | Responsabilità Principale |
| :--- | :--- | :--- |
| **Bootstrap Profiler** | `agents/00_bootstrap_profiler.md` | Analizza l'archivio storico Substack ed estrae la guida stilistica (`style_guide.md`) e l'identità visiva (`visual_style.md`). |
| **Topic Scout** | `agents/01_topic_scout.md` | Monitora trend, paper e notizie web evitando argomenti già trattati; propone 3 pitch con "Why Now" e bozza di scaletta. |
| **Sparring Partner** | `agents/02_sparring_partner.md` | Dialoga criticamente con l'autore sull'outline, sollevando salti logici e le obiezioni del lettore scettico (senza mai riscrivere la scaletta). |
| **Copy Editor** | `agents/03_copy_editor.md` | Analizza la prima bozza, individua refusi, sintassi involuta e cliché AI vietati, producendo una tabella diff (`04_review_diff.md`). |
| **Packaging Specialist** | `agents/04_packaging_agent.md` | Ottimizza l'open-rate formulando 5 varianti di Subject Line, 2 Preview Text (<90 caratteri) e la CTA finale in `metadata.json`. |
| **Art Director & Visual Designer** | `agents/05_art_director.md` | Estrae la metafora concettuale dell'articolo, applica la palette e le direttive di `visual_style.md`, progetta il prompt in inglese e genera la copertina 16:9 (`assets/cover.png`) via Nano Banana MCP. |
| **Substack Publisher** | `agents/06_substack_publisher.md` | Sanitizza il Markdown, richiede conferma esplicita dell'autore e carica la bozza privata completa di cover e metadati su Substack via MCP. |

---

## 📁 Struttura del Progetto

```text
.
├── .gitignore                      # Protezione chiavi, venv e file temporanei
├── README.md                       # Documentazione completa dell'infrastruttura
├── AGENTS.md                       # Master system prompt & orchestratore dei comandi
├── config/
│   ├── mcp_servers.json.example    # Esempio di configurazione dei server MCP
│   ├── style_guide.md              # Voce dell'autore, tono, blacklist ed estratti gold-standard
│   ├── visual_style.md             # Direttive estetiche, palette cromatica, negative prompt (per Art Director)
│   └── workflow_config.yaml        # Parametri globali (lingua, naming uscite, aspect ratio)
├── agents/                         # Moduli sub-agentici caricati dall'harness
│   ├── 00_bootstrap_profiler.md    # Setup: Profilazione stile e visual da Substack MCP
│   ├── 01_topic_scout.md           # Step 0: Ricerca trend + Substack read (DDG / Native)
│   ├── 02_sparring_partner.md      # Step 1: Analisi logica e critica della scaletta
│   ├── 03_copy_editor.md           # Step 2: Correzione bozza, refusi e ritmo
│   ├── 04_packaging_agent.md       # Step 3: Subject line, preview text e CTA
│   ├── 05_art_director.md          # Step 4: Direzione artistica, concept e generazione cover via Nano Banana MCP
│   └── 06_substack_publisher.md    # Step 5: Validazione e upload draft via Substack MCP
├── templates/                      # Scheletri standard dei checkpoint
│   ├── 00_pitch_template.md        # Formato per le 3 proposte di topic
│   ├── 01_outline_template.md      # Scaletta dell'autore a punti
│   ├── 02_draft_template.md        # Template prima stesura Markdown
│   └── 03_metadata_template.json   # Metadati per Substack (titoli, cover, slug)
├── drafts/                         # Workspace delle uscite (File-as-State pattern)
│   └── issue-NN/                   # Cartella della singola uscita (es. issue-01, issue-05)
│       ├── 00_pitches.md           # Proposte di topic (Topic Scout)
│       ├── 01_outline.md           # Scaletta a punti dell'autore
│       ├── 02_sparring.md          # Verbale di revisione e obiezioni (Sparring Partner)
│       ├── 03_draft.md             # Prima stesura completa dell'autore
│       ├── 04_review_diff.md       # Tabella diff con correzioni e refusi (Copy Editor)
│       ├── metadata.json           # Titoli, preview text, CTA e metadati cover
│       └── assets/                 # Asset multimediali dell'uscita
│           └── cover.png           # Copertina 16:9 generata dall'Art Director
└── .agents/
    ├── mcp_config.json             # Configurazione locale dei server MCP
    ├── workflows/                  # Flussi esecutivi invocati dai comandi slash
    │   ├── bootstrap.md
    │   ├── scout.md
    │   ├── sparring.md
    │   ├── review.md
    │   ├── package.md
    │   ├── cover.md                # Flusso dedicato alla rigenerazione visiva (Art Director)
    │   └── publish.md
    └── skills/                     # Skill native per Antigravity CLI (agy)
        ├── bootstrap/SKILL.md
        ├── scout/SKILL.md
        ├── sparring/SKILL.md
        ├── review/SKILL.md
        ├── package/SKILL.md
        ├── cover/SKILL.md          # Skill nativa cover (Art Director)
        └── publish/SKILL.md
```

---

## 🔌 Configurazione Server MCP

Il workflow si integra nativamente con 3 server MCP configurati in `.agents/mcp_config.json` (vedi template `config/mcp_servers.json.example`):

1. **`substack`:** Lettura dell'archivio, statistiche, upload asset e creazione di bozze private (usato da Bootstrap Profiler, Topic Scout e Publisher).
2. **`duckduckgo`:** Ricerca web a zero token per lo scouting di trend recenti (usato da Topic Scout, con fallback a tool nativi).
3. **`nano-banana`:** Generazione visiva delle immagini di copertina (utilizzato programmaticamente dall'**Art Director**).

### Esempio di configurazione (`.agents/mcp_config.json`):

```json
{
  "mcpServers": {
    "nano-banana": {
      "command": "npx",
      "args": ["-y", "nano-banana-mcp"],
      "env": {
        "GEMINI_API_KEY": "LA_TUA_GEMINI_API_KEY"
      }
    },
    "substack": {
      "command": "npx",
      "args": ["-y", "substack-mcp@latest"],
      "env": {
        "SUBSTACK_PUBLICATION_URL": "https://tua-pubblicazione.substack.com/",
        "SUBSTACK_SESSION_TOKEN": "IL_TUO_COOKIE_SUBSTACK_SESSION_TOKEN",
        "SUBSTACK_USER_ID": "IL_TUO_SUBSTACK_USER_ID"
      }
    },
    "duckduckgo": {
      "command": "uvx",
      "args": ["duckduckgo-mcp-server"]
    }
  }
}
```

> ⚠️ **Regola Inviolabile sull'Esecuzione MCP:** Tutte le interazioni con i servizi avvengono direttamente tramite tool MCP integrati (`call_mcp_tool`). È severamente vietato eseguire script intermedi (curl, script Python/Node.js ad hoc) per effettuare chiamate alle API esterne.
> 
> 🔒 **Sicurezza:** Non committare mai credenziali su Git. Il file `.gitignore` include già `.agents/mcp_config.json`.

---

## 🚀 Setup Iniziale Una Tantum (`/bootstrap`)

Prima di redigere nuovi numeri, istruisci la redazione a conoscere la tua voce e la tua identità visiva:

1. Avvia la CLI dell'agente nel workspace.
2. Invia il comando:
   ```text
   /bootstrap
   ```
   *(oppure in linguaggio naturale: "Analizza il mio archivio Substack e crea le guide di stile")*.
3. L'agente interrogherà Substack via MCP scaricando i tuoi post recenti e popolerà automaticamente:
   * `config/style_guide.md`: analisi del ritmo, uso dei pronomi, lessico ricorrente, blacklist cliché e 2 estratti gold-standard.
   * `config/visual_style.md`: palette cromatica, texture, stile artistico e negative prompt che guideranno l'**Art Director** in ogni uscita.

---

## 🔄 Il Ciclo Editoriale Passo-Passo (File-as-State)

Ogni nuova uscita vive in una cartella dedicata dentro `drafts/` (es. `drafts/issue-01/`, `drafts/issue-05/`):

```text
[0. Scouting] -> [1. Outline] -> [2. Sparring] -> [3. Stesura] -> [4. Review] -> [5. Packaging] -> [6. Art Direction] -> [7. Deploy Draft]
```

### 1. Scouting dei Trend (`/scout`)
* **Sub-Agente:** Topic Scout (`agents/01_topic_scout.md`)
* **Comando:** `/scout` *(o "Cerca argomenti per la prossima uscita")*
* **Cosa fa:** Crea la nuova cartella incrementale (es. `drafts/issue-06/`), mappa gli ultimi articoli su Substack per evitare duplicati, cerca novità e trend via web e genera `00_pitches.md` con 3 proposte editoriali complete di "Why Now" e bozza di scaletta.

### 2. Scrittura dell'Outline (Autore)
* **Chi agisce:** L'autore.
* **Cosa fa:** Copia `templates/01_outline_template.md` in `drafts/issue-NN/01_outline.md` e compila la propria tesi, l'angolo originale e i punti cardine dell'argomentazione.

### 3. Sparring Partner Logico (`/sparring`)
* **Sub-Agente:** Sparring Partner (`agents/02_sparring_partner.md`)
* **Comando:** `/sparring` *(o "Metti alla prova la mia scaletta")*
* **Cosa fa:** Analizza criticamente `01_outline.md` dialogando direttamente nella sessione. Solleva le 2 obiezioni più insidiose di un lettore scettico e segnala passaggi argomentativi deboli. Salva il verbale in `02_sparring.md`. **Regola ferrea:** Non riscrive mai l'outline al posto tuo.

### 4. Prima Stesura dell'Articolo (Autore)
* **Chi agisce:** L'autore.
* **Cosa fa:** Basandosi su scaletta e verbale di sparring, redige la prima bozza completa in `drafts/issue-NN/03_draft.md` con la propria voce naturale.

### 5. Copy Editing & Diff Review (`/review`)
* **Sub-Agente:** Copy Editor (`agents/03_copy_editor.md`)
* **Comando:** `/review` *(o "Correggi la bozza")*
* **Cosa fa:** Confronta `03_draft.md` con `config/style_guide.md`, individua refusi, frasi farraginose e cliché AI vietati ("nel panorama odierno", "crocevia"). Genera la tabella `04_review_diff.md` con proposte mirate di micro-intervento senza alterare il testo originale. L'autore applica le correzioni gradite.

### 6. Packaging Editoriale (`/package`)
* **Sub-Agente:** Packaging Specialist (`agents/04_packaging_agent.md`) + Art Director (`agents/05_art_director.md`)
* **Comando:** `/package` *(o "Prepara titoli e packaging")*
* **Cosa fa:** Analizza la bozza approvata e compila `metadata.json`:
  * 5 varianti di Subject Line (Curiosity Gap, Beneficio Diretto, Provocatoria, Contro-intuitiva, Minimalista).
  * 2 Preview Text (<90 caratteri per client email mobile).
  * Domanda/CTA per stimolare i commenti finali.
  * Invoca contestualmente l'Art Director per creare la prima copertina ufficiale in `assets/cover.png`.

### 7. Direzione Artistica & Creazione Copertina (`/cover`)
* **Sub-Agente:** Art Director & Visual Designer (`agents/05_art_director.md`)
* **Comando:** `/cover` *(o "Rigenera la copertina", "Cambia il visual")*
* **Cosa fa:** L'Art Director è il visual designer e prompt engineer dedicato:
  1. **Metafora Concettuale:** Legge `03_draft.md` ed estrae la metafora o l'oggetto fisico emblematico del pezzo (evitando interpretazioni letterali o banali).
  2. **Stile & Direttive:** Consulta `config/visual_style.md` per applicare la palette cromatica, la texture e lo stile editoriale concordato.
  3. **Vincoli Rigorosi:**
     * ⛔ **NO TEXT IN IMAGE:** Nessuna scritta, lettera, logo o titolo nell'immagine (evita caratteri alieni o sbavature).
     * ⛔ **NO CLICHÉ AI:** Banditi robot umanoidi, cervelli luminosi, nodi di rete cosmici e grafica stock aziendale.
     * 📐 **Formato 16:9:** Aspect ratio nativo per miniature e card social.
     * 🌐 **Prompt in Inglese:** Ottimizzato per modelli di diffusione visiva.
  4. **Generazione & Salvataggio:** Invoca Nano Banana MCP e salva l'asset in `drafts/issue-NN/assets/cover.png`.
  5. **Metadati:** Aggiorna `metadata.json` con `local_path`, `prompt_used` e un `alt_text` accessibile in italiano.
* *Nota:* Il comando `/cover` può essere invocato in qualsiasi momento per esplorare composizioni alternative senza toccare i titoli o i testi dell'articolo.

### 8. Validazione e Caricamento Bozza (`/publish`)
* **Sub-Agente:** Substack Publisher (`agents/06_substack_publisher.md`)
* **Comando:** `/publish` *(o "Carica la bozza su Substack")*
* **Cosa fa:** Sanitizza il Markdown per l'editor Substack, mostra un riepilogo dettagliato per approvazione esplicita (Human-in-the-Loop), effettua l'upload della copertina creata dall'Art Director e crea la **Bozza (Draft)** su Substack. Restituisce all'autore il link privato per l'anteprima online e l'invio finale manuale.

---

## 🛠️ Comandi Rapidi e Mapping dei Moduli

| Comando Rapido | Linguaggio Naturale Equivalente | Sub-Agente Esecutore | Input / Output Coinvolti |
| :--- | :--- | :--- | :--- |
| **`/bootstrap`** | *"Fai il setup dello stile"*, *"Analizza il mio archivio"* | `agents/00_bootstrap_profiler.md` | **In:** Substack MCP<br>**Out:** `config/style_guide.md`, `config/visual_style.md` |
| **`/scout`** | *"Cerca argomenti per il prossimo numero"*, *"Trova trend"* | `agents/01_topic_scout.md` | **In:** Web Search + Substack MCP<br>**Out:** `drafts/issue-NN/00_pitches.md` |
| **`/sparring`** | *"Fai da sparring sul mio outline"*, *"Critica la scaletta"* | `agents/02_sparring_partner.md` | **In:** `01_outline.md`<br>**Out:** Dialogo chat + `02_sparring.md` |
| **`/review`** | *"Correggi la bozza"*, *"Fai il copy editing"* | `agents/03_copy_editor.md` | **In:** `03_draft.md` + `style_guide.md`<br>**Out:** `04_review_diff.md` |
| **`/package`** | *"Prepara titoli e packaging"*, *"Fai il packaging"* | `agents/04_packaging_agent.md` + `agents/05_art_director.md` | **In:** `03_draft.md`<br>**Out:** `metadata.json` + `assets/cover.png` |
| **`/cover`** | *"Rigenera la copertina"*, *"Cambia il visual dell'uscita"* | `agents/05_art_director.md` *(Art Director)* | **In:** `03_draft.md` + `visual_style.md`<br>**Out:** `assets/cover.png` + `metadata.json` |
| **`/publish`** | *"Invia la bozza su Substack"*, *"Crea il draft online"* | `agents/06_substack_publisher.md` | **In:** `03_draft.md`, `metadata.json`, `assets/cover.png`<br>**Out:** Bozza (Draft) privata su Substack |

---

## 🎨 Focus: Come Lavora l'Art Director

L'**Art Director** (`agents/05_art_director.md`) garantisce che ogni uscita abbia una copertina originale e memorabile, lontana dalle grafiche generiche generate con prompt superficiali:

1. **Lettura Critica del Testo:** Non si limita a parole chiave, ma individua la metafora guida dell'articolo (es. un telaio tessile meccanico per rappresentare l'orchestrazione software, un'incudine moderna per il tool building artigianale).
2. **Ingegnerizzazione del Prompt secondo le Direttive:**
   Il prompt viene formulato in inglese secondo la struttura codificata:
   ```text
   [Descrizione scena e metafora concreta], [Stile artistico e tecnica da visual_style.md], [Palette cromatica e accenti di luce], [Inquadratura 16:9, spazio negativo, no text, no watermark, editorial aesthetic]
   ```
3. **Controllo di Qualità Visivo:**
   * Nessun testo impresso nell'immagine (evita caratteri alieni o sbavature).
   * Rispetto della palette identitaria della pubblicazione definita in `config/visual_style.md`.
   * Formato 16:9 pronto per l'upload tramite Substack MCP come header e social preview card.
