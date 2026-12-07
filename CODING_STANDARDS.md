# Coding standards

Rule of thumb: **simple, built on existing best practice.** Follow the linked guides; only repo-specific rules are spelled out here. Each rule has a one-line why.

## Behaviour

1. **Report success only after the step has succeeded.** Print "done" or send a status line after the action, never before. *Why:* an early "ok" hides failures.
2. **A change that alters behaviour updates every doc that describes it, in the same PR** (README, comments, mod lists). *Why:* stale docs mislead the next reader.
3. **State each fact once.** No duplicated lines, lists or checks; reference the single source. *Why:* copies drift.

## Shell (`setup-*.command`, `scripts/*`, `Start/Stop` launchers)

4. Follow the [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html). *Why:* one agreed style.
5. Scripts start with `set -euo pipefail` and quote all expansions. *Why:* fail fast, no word-splitting surprises.
6. `shellcheck` must pass clean ([ShellCheck](https://www.shellcheck.net/)). Disable a check only on the line that needs it, with a reason. *Why:* catches bugs before users do.
7. Source `versions.env` with exactly one `# shellcheck disable=SC1091 # versions.env is plain VAR=value; checked without -x` line directly above the `.` line, once per file. *Why:* the file is plain `KEY="value"`, so following it adds nothing.
8. Check required tools (`curl`, `jq`, `zip`) are present before use and name any missing one. *Why:* a clear error beats a mid-run crash.

## Pins and mod lists

9. **Pin every jar to a Modrinth version id** (a `cdn.modrinth.com/data/<project>/versions/<id>/...` URL), never "latest". *Why:* reproducible installs.
10. **One place per pin:** plumbing versions live in `versions.env`; mods live in `mods.txt` / `mods-client.txt`. Scripts and docs read them, not copy them. *Why:* a bump touches one line.
11. **Mod lists by side:** `mods.txt` = needed on server and clients; `mods-client.txt` = client-only. Never list Fabric API, FabricProxy-Lite or CrossStitch there (installed from `versions.env`). *Why:* mismatched mods get players rejected as incompatible.
12. Verify downloaded jars and re-download bad ones. *Why:* truncated downloads crash the server.

## Secrets and third-party software

13. **Generate secrets at setup; never commit them.** Generated config, worlds, jars and logs stay git-ignored. *Why:* the repo is public.
14. **Never redistribute Mojang's `server.jar`** or any third-party jar; download from the official source at run time. *Why:* [Minecraft EULA](https://www.minecraft.net/eula).
15. **Use Gate, not Velocity.** The backend runs `online-mode=false` behind modern forwarding, with the same secret on both sides. *Why:* Velocity + `connect` kicks Fabric players (see README "Notes / lessons").

## Release and CI

16. `.mrpack` output follows the [Modrinth modpack format](https://support.modrinth.com/en/articles/8802351-modrinth-modpack-format-mrpack). Server-only plumbing is marked client-unsupported. *Why:* launchers import it unchanged.
17. Release tags are [Semantic Versioning](https://semver.org/) with a `v` prefix (`v1.1.0`). *Why:* the workflow triggers on `v*` and names the pack from the tag.
18. GitHub Actions follow [security hardening](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions): grant the least `permissions` each workflow needs, and pin third-party actions to a full commit SHA (first-party `actions/*` to a major version at minimum). *Why:* limits damage from a compromised action or token.
