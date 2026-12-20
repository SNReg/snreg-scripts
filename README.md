# snreg-scripts

A library of detection and remediation scripts for SNReg-managed Linux devices. A **detect** script (Lua) checks one thing and reports pass or fail. A **remediate** script (Bash) fixes it. Paired in a `script` policy, the agent runs detect, remediates on a failure, then detects again, on a schedule.

SNReg is a self-hosted IT operations platform for Linux fleets: identity, device management, assets and ticketing on one data model, shipped as one Rust server binary plus PostgreSQL. The full set of repositories is listed in [snreg-docs](https://github.com/SNReg/snreg-docs).

## Scripts

| Name | Detect | Remediate |
|---|---|---|
| `ssh-root-login` | Direct root login over SSH is disabled (`PermitRootLogin no`) | Sets it and reloads sshd |

## Using a script

Upload it to your server, in the web UI under **Scripts** or with the CLI:

```sh
snreg script push detect/ssh-root-login
snreg script push remediate/ssh-root-login
```

Devices only run scripts with a valid signature. Then create a `script` policy that points at the two scripts, or run one once on some devices with `snreg device run`.

## Writing one

```
detect/<name>/script.lua      + manifest.toml
remediate/<name>/script.sh    + manifest.toml
```

- **Detect scripts** run in the agent's Lua sandbox (Luau). They have no `io`, `os`, `require` or `load`, only the sandbox API: `snreg.read_file`, `snreg.exec` (allow-listed programs only), `snreg.os` and `snreg.log`. They return `{ status = "pass" | "fail" | "error", message = "…", data = { … } }`.
- **Remediation scripts** start with `set -euo pipefail` and are idempotent: a second run changes nothing. They touch only what their manifest describes.
- **The manifest** gives `name`, `version`, `description`, `distros` (the distros it's tested on), `requires_root` and `timeout_s`. A detect manifest names its `remediation`.

## Checks

```sh
luacheck detect ci
shellcheck remediate/*/script.sh
lua5.4 ci/test-detect.lua      # runs detect scripts against fixture files with a stubbed sandbox
```

CI runs all three on every PR. `snreg-agentd lua-run <file>` runs a detect script in the real sandbox on a device.

## License

Apache-2.0, see `LICENSE`.
