# Luffy Arm v1.12.1

The toolkit pins Luffy Arm to release v1.12.1, commit 66bbe82a2f72e7893cd6c0e87b301ef421bc8806. Its product installer installs the core and ON/OFF companion skills together and removes obsolete product files. Server configuration, keys and session records remain outside the skill installation.

After updating the toolkit, run `git submodule update --init --recursive` and its installer for your chosen agent. To update only Luffy Arm, use `LUFFY_ARM_DIR=/path/to/skills bash skills/luffy-arm/install.sh`; this avoids changing unrelated skills or MCP configuration.

Register each server once:

```bash
luffy target add my-lab --params ~/.config/luffy-arm/params.sh --name "My lab"
luffy target add my-cluster --password --host login.example.org --user my-account --name "My cluster"
luffy target default my-lab
luffy tlist
luffy fullpower on my-lab 120000
luffy fullpower on my-cluster --password 120000
luffy fullpower status --all
luffy fullpower off --all
```

Key authentication may prompt for the private key's passphrase. Password authentication prompts inside OpenSSH. The human enters the secret; neither mode passes it to an agent. Password sessions detach after authentication. Repeated ON reuses the verified session/key and preserves its original expiry.

Agents keep a small login budget per registered server: two immediate attempts, then one per 65 s, stopped after four failures at the server until the user acts. Failures and stops are shown in the conversation and as desktop notifications. The installer registers its hooks (`scripts/login-budget.py`) for Claude Code and Codex; scripts and background loops connect through `luffy connect run TARGET -- CMD`. Check with `luffy connect status`. The budget is on by default; `luffy connect budget off` turns it off until `luffy connect budget on`, which is not recommended.

The default target is explicit when multiple servers are registered. Existing params-only commands still work before registration. Password sessions inherit personal-account permissions, rather than the optional cc ACL isolation. Host keys must already be trusted; no remote setup is performed by target registration.

Per-server skill entries can be thin local wrappers selecting a registered target ID and reading the shared Luffy Arm skill. Keep real server/account details local; they are not part of this toolkit.

[Release](https://github.com/Ares960826/luffy-arm/releases/tag/v1.12.1) · [Target grammar](https://github.com/Ares960826/luffy-arm/blob/v1.12.1/references/targets.md) · [Session lifecycle](https://github.com/Ares960826/luffy-arm/blob/v1.12.1/references/user-sessions.md)
