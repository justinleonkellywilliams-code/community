<img src="https://www.fedramp.gov/fedramp-logo-inverse-simple.svg" height="200" width="200">

# Community Repository

This repository is for FedRAMP's two active community working groups that are open entirely to the public. These working groups interact in public on GitHub Discussions with monthly summary recap sessions hosted on Zoom by FedRAMP.

## FedRAMP 20x

This group focuses on exploring how FedRAMP can rely on automated validations to the greatest extent possible, and simply documentation and management requirements by relying on existing best practices and commercial security frameworks.

- [Discussion forum link](https://github.com/FedRAMP/community/discussions/)
- [Google Meet Link](https://meet.google.com/usc-stjx-zzj) for monthly recap sessions

## FedRAMP Rev5

This group focuses on grounding all Rev5 authorization and monitoring processes in modern security practices; revising and modifying the existing approach to enable commercial cloud providers to better deliver their services to the government.

- [Discussion forum link](https://github.com/FedRAMP/community/discussions/)
- [Google Meet Link](https://meet.google.com/hzp-dgon-xwo) for monthly recap sessions

## Meeting recordings

All recordings of past meetings for all working groups are at our YouTube channel, [youtube.com/c/FedRAMP](https://www.youtube.com/c/FedRAMP).cat << 'UNIFIED_EOF' > ~/dexhedron_unified_all.sh
#!/usr/bin/env bash
set -euo pipefail

export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
nvm use 22 >/dev/null 2>&1 || true

DEX_ROOT="$HOME/.dexhedron"
DEX_BIN="$DEX_ROOT/bin"
DEX_LOGS="$DEX_ROOT/logs"
DEX_VAULT="$DEX_ROOT/sovereign_vault"
REPOS_DIR="$HOME/dexhedron_repos"
MIRRORS_ROOT="$HOME/sovereign-mirrors"
SYNC_CFG="$HOME/.config/sovereign-sync"
SYSTEMD_USER="$HOME/.config/systemd/user"

mkdir -p "$DEX_BIN" "$DEX_LOGS" "$DEX_VAULT" "$REPOS_DIR" \
         "$MIRRORS_ROOT/external" "$MIRRORS_ROOT/ledger" "$MIRRORS_ROOT/staging" \
         "$SYNC_CFG" "$SYSTEMD_USER"

chmod 700 "$DEX_ROOT" "$DEX_VAULT" "$MIRRORS_ROOT" "$MIRRORS_ROOT/external" "$MIRRORS_ROOT/ledger" "$SYNC_CFG"

echo "=================================================================="
echo "[1/6] Configuring Isolated External Mirrors (endpoints.env 0600)"
echo "=================================================================="
cat << 'ENVEOF' > "$SYNC_CFG/endpoints.env"
# Sovereign Sync External Endpoints (chmod 0600)
EXTERNAL_HTTPS_ENDPOINTS=""
EXTERNAL_GIT_MIRRORS="https://github.com/justinleonkellywilliams-code/community.git https://github.com/justinleonkellywilliams-code/digitalgov.gov.git https://github.com/justinleonkellywilliams-code/input-device-manager.git"
MIRROR_CLASSIFICATION="EXTERNAL_NON_OWNER_REF"
SYNC_TIMEOUT_SEC=15
ENVEOF
chmod 600 "$SYNC_CFG/endpoints.env"

echo "=================================================================="
echo "[2/6] Installing Core Codex Engine (127.0.0.1:8000) & SAIO Officer (127.0.0.1:8079)"
echo "=================================================================="
if [ -f "$HOME/dexhedron_autonomous_bootstrap.sh" ]; then
  bash "$HOME/dexhedron_autonomous_bootstrap.sh"
fi

if [ -f "$MIRRORS_ROOT/saio_mirror_officer.py" ]; then
  chmod 700 "$MIRRORS_ROOT/saio_mirror_officer.py"
  python3 "$MIRRORS_ROOT/saio_mirror_officer.py" --audit-once || echo "  [!] SAIO audit reported a gate check warning; inspect ledger."
fi

echo "=================================================================="
echo "[3/6] Wiring Isolated External Hook into sync-10-31-98-27.sh"
echo "=================================================================="
cat << 'SYNCEOF' > "$HOME/sync-10-31-98-27.sh"
#!/usr/bin/env bash
set -euo pipefail

sync_external_sovereign_sources() {
  local env_file="${HOME}/.config/sovereign-sync/endpoints.env"
  local staging_dir="${HOME}/sovereign-mirrors/staging/$(date -u +%Y%m%dT%H%M%SZ)"
  local manifest_log="${HOME}/sovereign-mirrors/ledger/external_sync_sha256.log"

  [ -r "${env_file}" ] || return 0
  # shellcheck disable=SC1090
  source "${env_file}"

  mkdir -p "${staging_dir}" "$(dirname "${manifest_log}")"
  chmod 700 "${staging_dir}" "$(dirname "${manifest_log}")"

  # Non-blocking external block so 127.0.0.1 and ADB pipelines never abort
  set +e

  for repo_url in ${EXTERNAL_GIT_MIRRORS:-}; do
    case "${repo_url}" in
      https://github.com/*.git)
        local slug
        slug=$(basename "${repo_url}" .git)
        if [ -f "${HOME}/sovereign-mirrors/saio_mirror_officer.py" ]; then
          python3 "${HOME}/sovereign-mirrors/saio_mirror_officer.py" \
            --audit-once --repo-url "${repo_url}" \
            > "${staging_dir}/${slug}_mirror_audit.json"
          if [ -s "${staging_dir}/${slug}_mirror_audit.json" ]; then
            sha256sum "${staging_dir}/${slug}_mirror_audit.json" >> "${manifest_log}"
          fi
        fi
        ;;
      *)
        echo "[WARN] Skipping unrecognized git mirror: ${repo_url}" >&2
        ;;
    esac
  done

  for url in ${EXTERNAL_HTTPS_ENDPOINTS:-}; do
    case "${url}" in
      https://*.com/*|https://*.net/*|https://*.com|https://*.net)
        local out_file="${staging_dir}/$(printf '%s' "${url}" | sha256sum | awk '{print $1}').payload"
        if curl -fsSL --max-time "${SYNC_TIMEOUT_SEC:-15}" "${url}" -o "${out_file}"; then
          sha256sum "${out_file}" >> "${manifest_log}"
        else
          echo "[WARN] External endpoint unreachable (non-blocking): ${url}" >&2
        fi
        ;;
      *)
        echo "[WARN] Rejected non-compliant external URL: ${url}" >&2
        ;;
    esac
  done

  set -e
}

sync_external_sovereign_sources
SYNCEOF
chmod 700 "$HOME/sync-10-31-98-27.sh"
bash -n "$HOME/sync-10-31-98-27.sh" && echo "  [+] sync-10-31-98-27.sh verified clean"

echo "=================================================================="
echo "[4/6] Syncing & Building Owner Repositories + Copilot MCP Guardrails"
echo "=================================================================="
OWNER_REPOS=(
  "https://github.com/jl806will3117-wq/peps.git"
  "https://github.com/jl806will3117-wq/Playrself-.git"
  "https://github.com/justin-leon-kelly-williams-group/justin-leon-kelly-williams-project.git"
  "https://github.com/jl806will3117-wq/cloudflare-docs.git"
)

for url in "${OWNER_REPOS[@]}"; do
  name=$(basename "$url" .git)
  if [ -d "$REPOS_DIR/$name/.git" ]; then
    git -C "$REPOS_DIR/$name" pull --ff-only 2>/dev/null || true
  else
    git clone "$url" "$REPOS_DIR/$name" 2>/dev/null || echo "  [!] Clone skipped for $name"
  fi
done

echo "=================================================================="
echo "[5/6] Enabling Nonstop User-Space Services & ADB Mesh Tunnels"
echo "=================================================================="
if [ -f "$MIRRORS_ROOT/saio_mirror_officer.py" ] && command -v systemctl >/dev/null 2>&1; then
  cat << 'SVCEOF' > "$SYSTEMD_USER/saio-mirror-audit.service"
[Unit]
Description=SAIO Mirror Security Officer (127.0.0.1:8079)
After=network-online.target

[Service]
Type=simple
ExecStart=/usr/bin/python3 %h/sovereign-mirrors/saio_mirror_officer.py --interval 900
Restart=on-failure
RestartSec=10
UMask=0077

[Install]
WantedBy=default.target
SVCEOF
  systemctl --user daemon-reload 2>/dev/null || true
  systemctl --user enable --now saio-mirror-audit.service 2>/dev/null || true
fi

if command -v adb >/dev/null 2>&1; then
  for serial in $(adb devices | awk 'NR>1 && $2=="device" {print $1}'); do
    for port in 8000 3000 4300 8079 8080 8081 23986 3690; do
      adb -s "$serial" reverse "tcp:${port}" "tcp:${port}" 2>/dev/null || true
    done
    echo "  [+] Bridged all 8 loopback ports -> Android node $serial"
  done
fi

echo "=================================================================="
echo "[6/6] Running Full Cross-App Export & Live Loopback Health Check"
echo "=================================================================="
if [ -f "$HOME/sync_all_services.sh" ]; then
  bash "$HOME/sync_all_services.sh"
fi

for endpoint in \
  "http://127.0.0.1:8000/api/v1/health" \
  "http://127.0.0.1:8079/api/saio/mirror-status" \
  "http://127.0.0.1:4300/" \
  "https://master-codex-integrate--will79leon.replit.app" \
  "https://sovereign-codex-seven.vercel.app" \
  "https://truth-aligner.vercel.app" \
  "https://alltogether-olive.vercel.app"; do
  code=$(curl -s -o /dev/null -w "%{http_code}" --max-time 6 "$endpoint" 2>/dev/null || echo "000")
  printf "  %-55s -> HTTP %s\n" "$endpoint" "$code"
done

echo "[+] Unified Dexhedron Sovereign Codex + SAIO integration complete."
UNIFIED_EOF
chmod +x ~/dexhedron_unified_all.sh && bash ~/dexhedron_unified_all.sh

