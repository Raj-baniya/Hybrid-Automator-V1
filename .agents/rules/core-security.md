---
trigger: glob
globs: "app/core/**/*.py"
---

# Core Security & Runtime Boundary Rules (`app/core/`)

1. **Subprocess Discipline:** Never import `subprocess` directly outside `app/core/subprocess_safe.py`. Always call `run_safe([...])` with `shell=False` and `PYTHONUTF8=1`.
2. **Zero Plaintext Secrets:** Every API key, OAuth token, and pairing secret must route through `app/core/secrets_vault.py` (Windows DPAPI / Credential Manager). Never log or write raw secrets to SQLite or JSON.
3. **3-Layer Fail-Closed Network Egress:**
   - Static `ast_gate.py` blocks raw `socket`, `ctypes`, `subprocess`, `winreg`, `os.system`, `eval`, and `exec`.
   - Runner `sitecustomize.py` rejects any non-`127.0.0.1:<proxy_port>` socket connection except explicitly allowlisted localhost bridges (`localhost:9000`).
   - Conductor `egress_proxy.py` blocks 100% of external traffic if `allowed_domains` is missing or empty.
4. **OS Containment & IPC Watchdog:** Bind worker processes to Windows Job Objects (`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`, CPU/RAM caps) and enforce Owner-DACL Named Pipes (`\\.\pipe\HA_Conductor_<SID>`) with a 2.0s heartbeat ping and <= 6.0s hard kill watchdog.
5. **Byte-Exact Undo:** Pack file backups into `files.tar.zst` (50 MB per-file cap with `zipfile` fallback) and remove stale `-wal` and `-shm` sidecars before restoring `db_state.bak`.
